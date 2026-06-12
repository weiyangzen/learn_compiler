# Research: sources/linux/tools/arch/riscv/include/uapi/asm/perf_regs.h

## Purpose
This UAPI header defines RISC-V perf sample register indexes for PC and the standard integer register ABI names.

## Important APIs/Data Structures
- `enum perf_event_riscv_regs` includes `PERF_REG_RISCV_PC`, RA, SP, GP, TP, T0-T2, S0-S1, A0-A7, S2-S11, and T3-T6.
- `PERF_REG_RISCV_MAX` terminates the enum.

## Control Flow
There is no runtime flow. Perf uses the enum as stable register index and mask positions.

## Dependencies
The header is self-contained.

## Integration Points
Perf sampling, unwind support, and user tools decode RISC-V register samples using this numbering.

## Risks
The enum follows ABI names rather than raw x-number order after PC. Consumers must not assume direct numeric register mapping without consulting the enum.

## Test/Build Signals
Successful RISC-V perf builds and sample dumps that correctly label PC, RA, SP, and argument registers are expected.
