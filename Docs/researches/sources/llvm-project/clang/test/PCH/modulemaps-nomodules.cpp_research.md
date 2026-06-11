# Research: sources/llvm-project/clang/test/PCH/modulemaps-nomodules.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/modulemaps-nomodules.cpp`
Purpose: ensures Clang can serialize a PCH that included a header associated with a module map even when compiling in “no modules” mode. The only visible dependency is `header.h` plus a forced `-fmodule-map-file` in the run line; the test is explicitly about not crashing, not about semantic output. Integration role is coexistence of module-map metadata with plain PCH builds.
