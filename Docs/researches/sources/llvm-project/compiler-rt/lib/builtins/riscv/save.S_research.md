# Research: sources/llvm-project/compiler-rt/lib/builtins/riscv/save.S

## Purpose
Provides RISC-V libgcc-compatible save helper entry points for callee-saved registers.

## Important APIs/Data Structures
- assembly globals: `__riscv_save_12`, `__riscv_save_11`, `__riscv_save_10`, `__riscv_save_9`, `__riscv_save_8`, `__riscv_save_7`, `__riscv_save_6`, `__riscv_save_5`, `__riscv_save_4`, `__riscv_save_3`, `__riscv_save_2`, `__riscv_save_1`, `__riscv_save_0`.

## Control Flow
Control enters through exported assembly labels, mutates architecture registers and stack slots according to the target ABI, optionally loops for probing or grouped save/restore work, then returns with the target return instruction.

## Dependencies
- conditional compilation: `__riscv_xlen == 32`, `__riscv_abi_rve`, `__riscv_xlen == 64`.
- depends on target assembler syntax, psABI register names, and any included compiler-rt assembly macros.

## Integration Points
Integrated through compiler-rt builtins as an implementation of compiler-emitted helper symbols; callers are generated code, libgcc ABI compatibility layers, platform runtimes, or target startup code.

## Risks
- ABI drift is high risk: register saves, stack alignment, symbol names, and unwind expectations must match the target psABI exactly.

## Test/Build Signals
- source file size observed: 246 lines.
- build signal comes from target assembler acceptance plus link or ABI tests that reference the exported labels.
