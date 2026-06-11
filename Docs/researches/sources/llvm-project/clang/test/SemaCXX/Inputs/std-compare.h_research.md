# Research: sources/llvm-project/clang/test/SemaCXX/Inputs/std-compare.h

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/SemaCXX/Inputs/std-compare.h`
A hand-written minimal `<compare>` model implementing `partial_ordering`, `weak_ordering`, and `strong_ordering` with the expected hidden friend operators and conversions. It is ABI/tooling-relevant for tests around `<=>` lookup because Clang expects this rough structural shape when synthesizing comparison category results.
