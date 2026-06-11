# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-use_device-clause.c

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-use_device-clause.c`
- Purpose: Sema validation for `use_device` with `-Wopenacc-extension`.
- Key symbols/config: Accepts simple variables and arrays; emits warnings for sub-arrays as an extension-like invalid form; rejects composite members, arbitrary expressions, bad sub-array bounds, and invalid placement on `data`, `enter data`, and `exit data`.
- Integration/risk/study notes: `use_device` has stricter operand rules than general data clauses: valid variable name or array name only. The warning/error split is important because sub-array handling is intentionally softer here than in most clause validators.
