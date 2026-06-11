# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-present-clause.c

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-present-clause.c`
- Purpose: Sema checks for `present` clause operands and placement.
- Key symbols/config: Accepts legal variable/object forms on `data default(none) present(...)`, rejects invalid expressions and bad sub-arrays, and rejects the clause on `enter data`, `exit data`, and `host_data`.
- Integration/risk/study notes: This documents `present` as data-only within this construct family. It shares the standard OpenACC variable validator used by most data clauses.
