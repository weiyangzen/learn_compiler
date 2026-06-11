# Research: sources/llvm-project/clang/test/Index/skipped-function-bodies.cpp

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/skipped-function-bodies.cpp`
Purpose: non-template baseline for skipped-body behavior. It defines `with_body`, declares `without_body`, and uses both in `x`; `CHECK` expects only the undefined-inline warning for `without_body`. Study note: compare this with `skipped-bodies-templates.cpp` to separate generic inline handling from template-specific handling.
