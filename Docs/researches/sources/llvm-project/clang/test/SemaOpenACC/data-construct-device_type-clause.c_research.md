# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-device_type-clause.c

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-device_type-clause.c`
- Purpose: Sema rules for clause ordering around `device_type`/`dtype` on `data`.
- Key symbols/config: Accepts `async`, `wait`, and device-type clauses around `default(none)`, but rejects `if`, data-motion clauses, `default`, and others after an active `device_type` region. Diagnostics use “may not follow a 'device_type' clause” plus an active-clause note.
- Integration/risk/study notes: This file documents regioned clause-order semantics rather than just clause validity. It is important for parser state management once `device_type` starts a restricted clause subregion.
