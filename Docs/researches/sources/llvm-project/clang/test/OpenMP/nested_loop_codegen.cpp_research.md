# Research: sources/llvm-project/clang/test/OpenMP/nested_loop_codegen.cpp

Source group: `group-005882-187eb2fa08b6`
Grouped report: `Docs/researches/groups/group-005882-187eb2fa08b6_research.md`

## `sources/llvm-project/clang/test/OpenMP/nested_loop_codegen.cpp`
- Purpose: extensive IR regression test for nested `#pragma omp loop` inside `#pragma omp parallel`, under classic CodeGen and IRBuilder paths, with/without PCH and debug info, and under `-fopenmp-simd`.
- Important symbols/config: `outline_decl` tests an outer-scope `k`; `inline_decl` tests inner declaration `int k`. `CHECK1-4` assert outlined helper structure, runtime calls (`__kmpc_fork_call`, `for_static_init/fini`, barriers), generated captured-statement helpers, and debug metadata stability.
- Dependencies/integration/risk: one of the densest integration tests here, covering parser, semantic capture, outlined-function ABI, debug info, IRBuilder parity, and PCH serialization. Fragile by design; a good study source for end-to-end OpenMP loop lowering.
