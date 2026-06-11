# Research: sources/llvm-project/clang/test/AST/ast-print-int128.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-int128.cpp`
Purpose: tests printing of `__int128_t` / `__uint128_t` as NTTP types inside overload resolution context. Important symbols are two overloads of `f` and alias `T = decltype(f<0>())`; the expected output is that `f<0>` prints without target-dependent confusion. This is ABI/type-system relevant because 128-bit integer spelling differs across targets.
