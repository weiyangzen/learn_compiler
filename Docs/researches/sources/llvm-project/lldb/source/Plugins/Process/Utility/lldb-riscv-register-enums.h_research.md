# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/lldb-riscv-register-enums.h

## Purpose
This header defines LLDB internal register numbers for RISC-V. Comments note that enum values follow Linux `user_regs_struct` order and are used as byte-offset indices by register info macros.

## Important APIs/data structures
The enum defines GPRs beginning with `pc`, then `x1`-`x31`, then `x0`, ABI aliases (`zero`, `ra`, `sp`, `gp`, `tp`, temporaries, saved registers, and arguments), FPRs `f0`-`f31` plus `fcsr` with ABI aliases, vector registers `v0`-`v31`, group boundary markers, and `k_num_registers_riscv`.

## Control flow
There is no runtime control flow. Numeric order is the data contract. Aliases reuse physical enum values instead of creating extra LLDB registers.

## Dependencies
The header has only a guard and no namespace. RISC-V register info headers include it and combine enum arithmetic with `GPR_OFFSET` and `FPR_OFFSET` macros.

## Integration points
`RegisterInfos_riscv32.h` and `RegisterInfos_riscv64.h` use these constants for LLDB register-kind values and register-bank offset calculations. Native and remote register contexts rely on the group boundaries for set construction and feature-dependent vector exposure.

## Risks
The unusual placement of `x0` after `x31` is deliberate for the Linux layout; moving it would break offsets. Lack of namespace can cause symbol collisions. Vector registers have fixed enum slots even though their byte size is scalable and corrected elsewhere.

## Test/build signals
Tests should verify enum/table order for GPRs, ABI aliases, `fcsr`, vector range boundaries, and both RV32/RV64 register info consumers.
