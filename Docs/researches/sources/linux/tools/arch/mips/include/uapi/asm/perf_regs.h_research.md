# Research: sources/linux/tools/arch/mips/include/uapi/asm/perf_regs.h

## Purpose
This UAPI header defines MIPS perf register indexes for PC and integer registers R1 through R31.

## Important APIs/Data Structures
- `enum perf_event_mips_regs` starts with `PERF_REG_MIPS_PC`.
- It enumerates `PERF_REG_MIPS_R1` through `PERF_REG_MIPS_R31`.
- `PERF_REG_MIPS_MAX = PERF_REG_MIPS_R31 + 1` bounds masks and arrays.

## Control Flow
There is no runtime flow. Perf uses the enum values as stable indexes.

## Dependencies
The header is self-contained.

## Integration Points
MIPS perf sampling, unwinding, and user tooling use these indexes for sampled register masks.

## Risks
The numbering omits R0 and starts with PC, so consumers must not assume a direct register-number-to-enum mapping. Enum changes are perf ABI changes.

## Test/Build Signals
Successful MIPS perf builds and correct sampled PC/GPR decoding are the relevant signals.
