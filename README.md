<h1 align="center">edu-sql</h1>

<p align="center">
  <b>SQL detective: an embeddable SQL and database trainer for school students.</b><br>
  A story case, a real SQLite database in the browser, and automatic checks of every query.
</p>

<p align="center">
  <a href="https://github.com/zavada123/edu-sql/actions/workflows/pages.yml"><img alt="Build and deploy" src="https://github.com/zavada123/edu-sql/actions/workflows/pages.yml/badge.svg?branch=main"></a>
  <a href="https://zavada123.github.io/edu-sql/"><img alt="Live demo" src="https://img.shields.io/badge/demo-live-2ea44f?logo=githubpages&logoColor=white"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue.svg"></a>
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-strict-3178c6?logo=typescript&logoColor=white">
  <img alt="React 19" src="https://img.shields.io/badge/React-19-61dafb?logo=react&logoColor=black">
  <img alt="SQLite in WASM" src="https://img.shields.io/badge/SQLite-sql.js-003b57?logo=sqlite&logoColor=white">
</p>

<p align="center">
  <a href="https://zavada123.github.io/edu-sql/"><b>Live demo</b></a> ·
  <a href="https://eduprostir.com/sql"><b>On EduProstir</b></a> ·
  <a href="#installation">Installation</a> ·
  <a href="#usage">Usage</a> ·
  <a href="#writing-a-case">Writing a case</a>
</p>

<p align="center">
  <a href="https://zavada123.github.io/edu-sql/"><img src="docs/screenshot.png" alt="edu-sql: the case dossier with the robot guide, the query terminal and the result panel" width="800"></a>
</p>

## Why

Children learn SQL faster when every query answers a question they care about. In `edu-sql` the student is a detective: the robotics cup is gone from the school lab the day before the olympiad, and the school database (door card log, canteen, forum posts) holds the answer. Each step teaches one SQL idea and gives a new clue for the detective notebook.

The student-facing interface is in Ukrainian. It was built for [EduProstir](https://eduprostir.com), a Ukrainian learning platform.

## Features

- **Real SQLite in the browser** through [sql.js](https://sql.js.org) (WASM). No server is needed.
- **Every query runs on a fresh copy** of the database, so `DELETE` or `DROP` cannot break the case.
- **Build steps:** the student creates and changes tables. The trainer compares the columns (names and SQLite type affinity, so `VARCHAR(30)` counts as `TEXT`) and the rows with the reference solution, then runs *trials*: test records that the table must accept or refuse. The student sees each trial with ✓ or ✗ and an explanation, so `CHECK (age >= 0)` and `CHECK (age > -1)` are both correct. Each step starts from the database of the reference solutions of the earlier steps, and foreign keys are on.
- **Checks by result, not by text:** the student's table is compared with the result of a reference query. Column names and (when the task does not ask for `ORDER BY`) the row order are ignored, so any correct query is accepted. A step can require words such as `JOIN` or `GROUP BY`.
- **Precise feedback in Ukrainian:** "5 columns, but 3 are needed", "too many rows, add a condition", "the rows are correct, but the order is different", and explanations of SQLite errors (`no such column`, `syntax error`, unclosed quotes, aggregates in `WHERE`, …).
- **Lessons:** each lesson says why the student needs the new words («Навіщо це») and why the case does not use another way («Чому не інакше»), for example `IS NULL` and not `= NULL`.
- **Story steps:** the robot Біт explains each new idea; answer steps ask the student to draw a conclusion from the data (a number or a name).
- **Hints** from gentle to almost the answer. Each hint lowers the score of the step a little.
- **Phone friendly:** one-tap SQL word buttons, and a tap on a table or column name in the schema inserts it into the query.
- **Protection from runaway queries:** a query that returns more than 5000 rows (for example, a join without `ON`) stops with a message.

Case 1, «Справа про зниклий кубок», covers `SELECT`, `WHERE`, `AND`, `OR`, `ORDER BY`, `LIMIT`, `LIKE`, `COUNT`, `GROUP BY`, `JOIN` and `BETWEEN` in 19 tasks and 9 lessons (grades 7–11).

Case 2, «Справа про фальшиве голосування», is for grades 9–11. It covers `DISTINCT`, `MIN`/`MAX`, `strftime`, `substr`, `HAVING`, `IS NULL`, `LEFT JOIN`, `JOIN` of three tables, subqueries and `NOT IN` in 21 tasks and 10 lessons. Its database of about 1 300 rows comes from `scripts/fake-votes-db.py`, a seeded generator that also prints the facts of the story.

Case 3, «Справа про загублені лапи», teaches the student to build a database: `CREATE TABLE`, column types, `INSERT`, `PRIMARY KEY`, `NOT NULL`, `DEFAULT`, `UNIQUE`, `CHECK`, `REFERENCES`, `ALTER TABLE`, `UPDATE` and `DELETE` in 27 tasks and 14 lessons, one idea per step. The student builds the tables of an animal shelter, and at the end the rules of these tables refuse forged adoption requests.

## Installation

The package ships as TypeScript source and is compiled by your app's bundler (Vite). Install it from GitHub and pin a commit:

```bash
npm install github:zavada123/edu-sql#<commit>
```

Peer dependencies: `react` and `react-dom` 19 or newer. The bundler must support `?url` imports (Vite does): the SQLite WASM file is served as an asset.

## Usage

```tsx
import { SqlDetective, lostCup } from "edu-sql"

<SqlDetective
  case={lostCup}
  initialProgress={saved}
  onChange={(progress) => saveDraft(progress)}
  onStepSolved={(report) => report.finished && saveGrade(report)}
/>
```

Render the component only in the browser: it loads SQLite in an effect.

`onStepSolved` receives a `Report`:

```json
{
  "caseId": "lost-cup",
  "stepId": "culprit",
  "solvedSteps": 14,
  "totalSteps": 14,
  "finished": true,
  "score": 0.94,
  "progress": { "caseId": "lost-cup", "solved": ["rooms", "…"], "answers": { "rooms": "SELECT * FROM rooms" }, "drafts": {}, "hintsUsed": { "forum": 1 } }
}
```

### Core without React

`edu-sql/core` has the cases and the checker without the UI, for tests or a server re-check. It is compiled to JavaScript in `lib/core` (run `npm run build:lib` after a change in `src/core`), so Node loads it without a bundler:

```ts
import initSqlJs from "sql.js"
import { Sandbox, checkCase, checkQuery, lostCup, allSteps } from "edu-sql/core"

const sandbox = new Sandbox(await initSqlJs(), lostCup.setup)
const step = allSteps(lostCup)[0]
checkQuery(sandbox, step, "SELECT * FROM rooms") // { kind: "ok" }

// Before a certificate: run every saved answer of the student again.
checkCase(sandbox, lostCup, progress.answers) // [{ stepId: "rooms", passed: true }, …]
```

`progress.answers` keeps the accepted query or answer of each solved step. `endExtra` puts your own content (for example a certificate form) on the final screen.

## SQL sandbox

`SqlSandbox` is a free SQL window next to the detective game: no tasks and no scores. The student creates a database (empty or from a template: «Бібліотека», «Магазин», «Школа: класи й оцінки» and the databases of the cases) or opens a file, writes any queries and sees the result. Demo: [`sandbox.html`](https://zavada123.github.io/edu-sql/sandbox.html).

- **A live database:** `CREATE`, `INSERT`, `UPDATE` and `DROP` change it. Foreign keys are on.
- **Every statement gets a result:** a tab for each table and a log («Додано 3 рядки», «Таблицю створено»). The run stops at the first error; the error shows its line, a Ukrainian explanation and the original SQLite text.
- **Run all** (Ctrl + Enter) or **run the selection** (Ctrl + Shift + Enter).
- **Schema panel:** tables and views, column types, keys, row counts; a tap inserts a name, «Переглянути» shows the first 100 rows.
- **Session history** and **undo** of the last 10 data changes (for databases up to 2 MB).
- **Limits:** 5000 rows per result; in a Web Worker a query stops after 5 seconds and the database returns to its last state; files up to 5 MB.
- **Import:** `.sqlite` / `.db` (header check), `.sql` scripts (for example `sqlite3 .dump`), `.csv` through a wizard (table name, separator `,` `;` tab, header row, UTF-8 or Windows-1251, column types guessed and editable). A CSV adds a table to the open database. Files can be dropped on the window.
- **Export:** the database as `.sqlite` or as an `.sql` dump, a result as `.csv` for Excel (UTF-8 with BOM, `;`) or to the clipboard, the query text as `.sql`, and a share link `#sql=…` with the query text and the template.

```tsx
import { SqlSandbox, decodeShare, loadFromBrowser, saveToBrowser } from "edu-sql"

const createWorker = () => new Worker(new URL("./sql-worker.ts", import.meta.url), { type: "module" })
// sql-worker.ts contains one line: import "edu-sql/worker"

<SqlSandbox
  createWorker={createWorker}
  initial={await loadFromBrowser("guest")}
  shared={decodeShare(location.hash)}
  onChange={(snapshot) => saveToBrowser("guest", snapshot)} // { name, template, queries, image }
/>
```

`onNewDatabase` comes when the student opens another database (a template, a file, a share link) instead of the saved one, before its first `onChange`: a host that keeps several databases starts a new record then. `onChange` comes after every change of the data, the query text or the name; `snapshot.image` is a new `Uint8Array` only when the data changed, so the host can save the file only then. Without `createWorker` the database runs on the page without a time limit. `edu-sql/sandbox` has the core without React (`LiveDatabase`, `DatabaseHost`, CSV helpers, templates) for tests.

### Practice tasks

The «Завдання» tab of the sandbox has query tasks on a template database (`practiceSets` in the core). The first set
follows grade 9, chapter 6 «Бази даних» (§6.1–6.2): fields, the key, sorting by one and several fields, filters with
`WHERE`, `AND` and `LIKE`. A check runs the query on a fresh copy of the template (`checkQuery`), so changes in the
live database do not break it. Marks of solved tasks stay in the browser (`localStorage`).

## Writing a case

A `Case` has the SQL that creates the database (`setup`), a description of the tables for the schema panel, the SQL words for the buttons under the editor (`chips`), chapters of steps and an ending. A `query` step has a reference `solution`; an `answer` step has a list of `accepted` answers. A `build` step has a reference `solution`, the `tables` whose columns and the `data` whose rows must match it, `trials`, and `after` (SQL that the trainer adds for the next steps). Every step runs on the case database after the solutions and `after` of the earlier build steps (`stepSandbox`). The test in `src/core/cases/lost-cup.test.ts` runs every reference solution and checks that the facts in the clues are true. Copy it for a new case.

## Development

```bash
npm install
npm run dev        # demo on http://localhost:5173
npm test           # unit tests
npm run build      # typecheck and build the demo
```

The demo saves progress in `localStorage`. With `?embed=1` it hides its header and sends `{ type: "edu-sql:report", report }` to the parent window.

## License

[MIT](LICENSE). The story, characters and drawings are original. SQLite runs in the browser through [sql.js](https://github.com/sql-js/sql.js) (MIT, installed as a dependency); SQLite itself is in the public domain.
