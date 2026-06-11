# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-create-clause.c

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-create-clause.c`
- Purpose: Sema diagnostics for `create` on `data` and `enter data`.
- Key symbols/config: Validates legal operands, deprecated aliases, out-of-bounds and non-array sub-array failures, invalid expressions, and forbidden use on `exit data`/`host_data`. Modifier coverage defines `zero` and `capture` as accepted on `data`, but only `zero` on `enter data`.
- Integration/risk/study notes: This file is the main acceptance matrix for create-clause modifiers; it explicitly rejects `always*` and `readonly`. It also confirms that clause appertainment is narrower than generic data-object parsing.
