# Research: sources/llvm-project/clang/test/Index/ignore-warnings-from-headers.h

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/ignore-warnings-from-headers.h`
Single-purpose header defining `f(int unusedInHeader) {}` so an included-file unused-parameter warning exists to suppress. It integrates directly with the companion `.cpp` test. Risk is intentional warning emission.
