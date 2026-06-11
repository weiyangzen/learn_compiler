# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-copyin-clause.c

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-copyin-clause.c`
- Purpose: Sema diagnostics for `copyin` clause validity on `data` and `enter data`.
- Key symbols/config: `Complete` aggregate plus locals/params exercise scalar, pointer, array, sub-array, and member references; `-verify` checks deprecated alias warnings, invalid variable forms, sub-array inference/range diagnostics, invalid modifiers, and illegal directive attachment (`exit data`, `host_data`).
- Integration/risk/study notes: This file defines accepted modifier sets for `copyin`: `always`, `alwaysin`, `readonly`, `capture` on `data`; `capture` rejected on `enter data`. It is a semantic contract for variable-shape validation and directive-specific clause admission.
