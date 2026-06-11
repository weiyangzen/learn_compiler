# Research: sources/llvm-project/clang/test/AST/ByteCode/enums-targets.cpp

Source group: `group-005012-7bdeffaf028c`
Grouped report: `Docs/researches/groups/group-005012-7bdeffaf028c_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/enums-targets.cpp`
Target-dependent enum-range warning test with separate RUN lines for i686, x86_64 Linux, x86_64 MSVC, and Hexagon. The only symbol is `enum E` with values beyond `long` range; its role is to isolate target-ABI-dependent diagnostic behavior so broader enum tests stay target-neutral.
