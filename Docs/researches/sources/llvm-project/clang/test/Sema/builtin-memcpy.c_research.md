# Research: sources/llvm-project/clang/test/Sema/builtin-memcpy.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-memcpy.c`
Purpose: regression test for `__builtin_memcpy` on zero-sized structs/arrays. Function `b` expects a size-warning instead of crashing; C++ adds a constexpr variant `b2` and notes GCC difference. Integration role: protects sanitizer/object-size diagnostics and constant-evaluator robustness on edge-size aggregates.
