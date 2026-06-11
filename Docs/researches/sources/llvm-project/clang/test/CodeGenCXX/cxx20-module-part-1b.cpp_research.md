# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx20-module-part-1b.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx20-module-part-1b.cpp`
Purpose: same pattern as the previous file but for a different partition unit, `Foo:impl`. The key symbol is `Quux()`, and the check ensures normal module function mangling rather than partition-specific spelling. Risk is mostly in module partition linkage handling.
