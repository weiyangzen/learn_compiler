# Research: sources/gcc/libitm/config/riscv/asm.h

## Purpose
Defines RISC-V assembler helper macros for load/store width, floating-point width, and saved jump-buffer size. It is the assembly portability layer supporting `config/riscv/sjlj.S`.

## Important APIs/Data Structures
Key macros are `GPR_L`, `GPR_S`, `SZ_GPR`, `LEN_GPR`, `FPR_L`, `FPR_S`, `SZ_FPR`, and `ADJ_STACK_SIZE`. The header also rejects unsupported `rv32e`/`rv64e` and unsupported floating-point `Q` extension configurations.

## Control Flow
Everything is preprocessor-driven from `__riscv_xlen` and `__riscv_flen`. The resulting constants determine how much stack space the assembly stub allocates and how it indexes the jump-buffer image.

## Dependencies
Depends on compiler-defined RISC-V ABI macros. `config/riscv/sjlj.S` is its direct consumer, and its stack-size assumptions must agree with `config/riscv/target.h`.

## Integration Points
This header is the mechanical bridge between chosen RISC-V ABI width and the transactional save/restore assembly. It indirectly affects unwind correctness and abort-path restoration.

## Risks
ABI additions beyond the enumerated cases will hard-fail at compile time. More subtly, changing any macro without updating the C-side jump-buffer layout would create offset mismatches that only surface at runtime.

## Test/Build Signals
Cross-builds for RV32 and RV64, with and without hardware floating point, are the primary build signals. Abort-path runtime tests validate that the macro-derived sizes are correct.
