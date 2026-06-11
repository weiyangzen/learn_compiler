# Research: sources/llvm-project/clang/test/CodeGenCXX/exceptions-seh-filter-uwtable.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/exceptions-seh-filter-uwtable.cpp`

- Purpose: ensures SEH filter funclets receive `uwtable` when unwind tables are requested.
- Important symbols/config: heavily macro-obfuscated setup ending in function `at()` with `__except (aq(*ar, _exception_code(), 0, 0))`.
- Dependencies/integration: targets MS ARM64 SEH funclet attribute propagation under `-funwind-tables=2`.
- Risks/study notes: mostly an attribute propagation regression. The macro noise is incidental; the filter helper definition is the real subject.
