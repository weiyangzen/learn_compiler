# Research: sources/linux/tools/arch/s390/include/uapi/asm/perf_regs.h

## Purpose
This UAPI header defines s390 perf register indexes for general-purpose registers, floating-point registers, PSW mask, and PC.

## Important APIs/Data Structures
- `enum perf_event_s390_regs` enumerates `PERF_REG_S390_R0` through `R15`.
- It then enumerates `PERF_REG_S390_FP0` through `FP15`.
- `PERF_REG_S390_MASK` and `PERF_REG_S390_PC` represent PSW mask and program counter.
- `PERF_REG_S390_MAX` terminates the enum.

## Control Flow
There is no runtime flow. Perf uses the enum values as mask bits and sample indexes.

## Dependencies
The header is self-contained.

## Integration Points
s390 perf sampling, register dumps, and userspace decoders consume this numbering.

## Risks
The enum order is ABI. Consumers must handle that PC follows the PSW mask after GPR and FPR blocks.

## Test/Build Signals
Successful s390 perf builds and correct sampled register decoding are the expected signals.
