# Research: sources/llvm-project/clang/test/AST/atomic-expr.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/atomic-expr.cpp`
AST-dump regression for builtin atomic expressions, both directly and through PCH serialization. `pr43370` and `foo` instantiate `__atomic_store_n` and `__atomic_compare_exchange_n` on arrays to verify `AtomicExpr` shape, implicit array-to-pointer decay, and argument order; risk is dump-format fragility, but it also guards serialization correctness.
