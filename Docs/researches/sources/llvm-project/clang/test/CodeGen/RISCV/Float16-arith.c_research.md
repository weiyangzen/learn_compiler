# Research: sources/llvm-project/clang/test/CodeGen/RISCV/Float16-arith.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/Float16-arith.c`
Purpose: Tests RISC-V `_Float16` arithmetic lowering with and without native half support.

Important symbols/configuration: Globals `x`, `y`, `z`; function `f16_add`. Runs cover RV32/RV64 with no half support, `+zfh`, and `+zhinx`.

Dependencies: Target feature handling for half-precision ops.

Integration role: Ensures Clang promotes half ops to float when necessary, and keeps native `half` arithmetic when target features support it.

Risks: Distinguishing “native half arithmetic support” from mere type support is crucial; `zhinx` is treated like native here.

Study notes: This is a clean before/after example of legalization happening in the front end’s emitted IR, not only later in backend lowering.
