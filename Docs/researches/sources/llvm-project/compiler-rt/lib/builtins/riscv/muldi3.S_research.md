# Research: sources/llvm-project/compiler-rt/lib/builtins/riscv/muldi3.S

## Purpose
Provides the RISC-V assembly wrapper for 64-bit integer multiplication via the shared multiply implementation include.

## Important APIs/Data Structures
- macros: `__mulxi3`.

## Control Flow
Control enters through exported assembly labels, mutates architecture registers and stack slots according to the target ABI, optionally loops for probing or grouped save/restore work, then returns with the target return instruction.

## Dependencies
- includes `int_mul_impl.inc`.
- conditional compilation: `__riscv_xlen == 64`.
- depends on target assembler syntax, psABI register names, and any included compiler-rt assembly macros.

## Integration Points
Integrated through compiler-rt builtins as an implementation of compiler-emitted helper symbols; callers are generated code, libgcc ABI compatibility layers, platform runtimes, or target startup code.

## Risks
- ABI drift is high risk: register saves, stack alignment, symbol names, and unwind expectations must match the target psABI exactly.

## Test/Build Signals
- source file size observed: 11 lines.
- build signal comes from target assembler acceptance plus link or ABI tests that reference the exported labels.
