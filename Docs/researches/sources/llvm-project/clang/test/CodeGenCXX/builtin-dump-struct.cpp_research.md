# Research: sources/llvm-project/clang/test/CodeGenCXX/builtin-dump-struct.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-dump-struct.cpp`
- Purpose: checks IR generation for `__builtin_dump_struct` over bases, members, private fields, and formatting callbacks.
- Key pieces: layout types `A`, `B`, `X`, `C`, variadic `format`, side-effect function `f()`, and entry points `g(C&)` / `h(X&)`; many `CHECK-DAG` constants validate emitted format strings.
- Integration / risks / study notes: ensures field traversal, base adjustment, and callback sequencing are correct; highly layout-sensitive because checks hard-code GEP indices, null-adjust branches, and string emission order.
