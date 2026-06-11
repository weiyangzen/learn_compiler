# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_is_device_ptr_ast_print.cpp

Source group: `group-005960-2a8340331220`
Grouped report: `Docs/researches/groups/group-005960-2a8340331220_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_is_device_ptr_ast_print.cpp`
Purpose: AST-printing regression test for `is_device_ptr` on the same combined OpenMP directive. It checks that Clang preserves and prints clause operands correctly, including member access rewriting and template instantiation output.

Important symbols/configuration: `SA::func`, templated `tmain`, and `main` host the pragmas. `RUN:` lines cover `-ast-print`, PCH generation/reload, and both `-fopenmp` and `-fopenmp-simd`; `expected-no-diagnostics` means this is a pure success/printing test. `FileCheck` assertions verify printed forms such as `this->k`, `this->z`, `this->aa`, `this->g`, and `this->da` for member references, plus instantiated template outputs for `T=int` and `T=int *`. Supporting types (`ST`, `SB`, `SC`, `SD`, `S2`-`S6`) mostly provide varied pointer/array/reference shapes; many are unused in pragma checks.

Dependencies/integration role: this is tied to Clang’s AST printer and PCH deserialization path, not just OpenMP sema. It ensures that accepted `is_device_ptr` operands survive pretty-printing identically after normal parsing and after loading from a precompiled header.

Risks: because `FileCheck` uses line-by-line `CHECK-NEXT`, formatting or printer normalization changes can break the test even if semantics stay correct. The file also relies on exact member qualification (`this->`) and deduced type spelling in template specializations.

Study notes: the meaningful coverage is that `is_device_ptr` accepts pointer variables, pointer references, arrays, array references, aggregates containing pointer data as arrays, and const arrays, and that AST printing preserves dependent-type expansion cleanly across instantiations.
