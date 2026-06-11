# Research: sources/llvm-project/clang/test/TableGen/wording-errors.td

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/TableGen/wording-errors.td`
Purpose: style-lint test for diagnostic wording rules. It intentionally triggers backend errors for diagnostics starting with capitalized words or ending with punctuation, while showing accepted edge cases like question marks and language names. Study note: this enforces editorial policy at TableGen time.
