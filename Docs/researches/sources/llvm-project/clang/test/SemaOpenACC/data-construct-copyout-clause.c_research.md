# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-copyout-clause.c

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-copyout-clause.c`
- Purpose: Sema coverage for `copyout` clause rules on `data` and `exit data`.
- Key symbols/config: Reuses `Complete` and local variables to test valid variable categories, sub-array bounds, deprecated alias warnings, illegal casts/expressions, and invalid use on `enter data`/`host_data`. Modifier matrix checks `always`, `alwaysout`, `zero`, `capture` as valid in `data`, with `capture` rejected for `exit data`.
- Integration/risk/study notes: This anchors the distinction between copyin and copyout modifier legality, especially banning `alwaysin`/`readonly`. It also fixes the shape-analysis behavior for pointers vs arrays and sub-array bound enforcement.
