# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-delete-clause.c

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-delete-clause.c`
- Purpose: Sema checks for `delete` clause operand validity and directive placement.
- Key symbols/config: Uses `Complete` plus locals to accept scalar/pointer/array/member references and reject arbitrary expressions, unary plus, invalid sub-arrays, and bad casts. It also rejects `delete` on `data`, `enter data`, and `host_data`.
- Integration/risk/study notes: This defines delete as `exit data`-only and shares the same object-shape validator as other data clauses. Study the diagnostics around sub-array inference and “not a valid variable name” for parser-to-sema boundary behavior.
