# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-target-mv-out-of-line-defs.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-target-mv-out-of-line-defs.cpp`
- Purpose: out-of-line definition variant of x86 target MV for a member function.
- Important symbols/config: `S::foo(int)` has `default`, `sse4.2`, and `arch=ivybridge` definitions out of class, with a declared but undefined `arch=sandybridge` variant. `bar()` must call the ifunc/resolver entry.
- Dependencies/integration: same MV machinery as inline member tests, but with family assembly across separated declarations/definitions.
- Risks: catches regressions where out-of-line variants fail to coalesce into one MV group. Good complement to the more expansive member-function file.
