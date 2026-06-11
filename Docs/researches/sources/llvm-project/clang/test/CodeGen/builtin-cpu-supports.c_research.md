# Research: sources/llvm-project/clang/test/CodeGen/builtin-cpu-supports.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-cpu-supports.c`
Purpose: cross-target regression for `__builtin_cpu_supports` / `__builtin_cpu_is` on x86_64, PPC, and RISC-V. `main`, `baseline`/`v2`/`v3`/`v4`, `test_ppc`, and `test_riscv` check that the frontend calls the right init helper and probes the right global feature words or PPC fixed-address loads with correct bitmasks/IDs. Integration role: defines frontend lowering of CPU feature queries to each target’s runtime contract. Risk/study note: this is target-runtime ABI codegen, not compile-time target-feature folding.
