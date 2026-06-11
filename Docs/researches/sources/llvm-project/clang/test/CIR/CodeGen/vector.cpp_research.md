# Research: sources/llvm-project/clang/test/CIR/CodeGen/vector.cpp

Source group: `group-005064-2ce078f64c9a`
Grouped report: `Docs/researches/groups/group-005064-2ce078f64c9a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/vector.cpp`
Purpose: the same broad vector codegen matrix as `vector-ext.cpp`, but for GNU-style `vector_size` types instead of `ext_vector_type`.

Important symbols/configuration: typedefs `vus2`, `vi4`, `vi6`, `uvi4`, `vf4`, `vd2`, `vll2`, `vh4`; globals `vec_a`, `b`, `c`, `d`; functions `foo`..`foo27`, logical helpers, and `ternary_expression_with_vec_cond`. Coverage includes fixed-width vector globals, aggregate/scalar/zero init, parameter passing, element extract/insert, arithmetic/bitwise ops, signed vs unsigned shifts, float compares, shuffles, `__builtin_convertvector`, `__builtin_vectorelements`, logical ops, half-precision widening, and vector ternaries.

Dependencies/integration role: same three-way check structure as the ext-vector test. It validates that CIR preserves Clang vector semantics for ABI-relevant `vector_size` types and maps them to stable LLVM vector operations.

Risks: this file also encodes known representation differences between CIR-lowered LLVM and OGCG, especially `undef` vs `poison` in dynamic shuffle construction. Since `vector_size` is ABI-facing, layout/alignment regressions on `<6 x i32>`, `<4 x half>`, and comparison result materialization (`sext <4 x i1> -> <4 x i32>`) are high-signal failure points.

Study notes: compare this file directly with `vector-ext.cpp` to isolate frontend-type spelling effects; most expected IR is intentionally parallel. Added cases `foo20`/`foo21`/`foo22`/`foo23` make ternary and shuffle semantics slightly clearer here than in the ext-vector variant.
