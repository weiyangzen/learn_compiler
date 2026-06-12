# Research: sources/linux/arch/sparc/include/uapi/asm/perfctr.h

## Purpose
Documents the legacy SPARC `sys_perfctr()` userspace API and PCR/PIC event encodings for UltraSPARC performance counters.

## Important APIs/Data Structures
- `enum perfctr_opcode` defines `PERFCTR_ON`, `PERFCTR_OFF`, `PERFCTR_READ`, `PERFCTR_CLRPIC`, `PERFCTR_SETPCR`, and `PERFCTR_GETPCR`.
- Privilege/mode bits `PRIV`, `SYS`, and `USR` plus many Ultra-I/II and Ultra-III event-selection constants encode PCR programming values.
- `struct vcounter_struct` packages two 64-bit virtual counters.

## Control Flow
The API flow is command-based: enable counters with accumulator pointers and initial PCR, optionally read/clear or change PCR, then disable. The file itself explicitly says the system call is no longer provided and that `perf_events` should be used instead.

## Dependencies
Self-contained UAPI header.

## Integration Points
Historical interface for SPARC PMU access. Modern integration is mostly documentary/compatibility-facing because the syscall is deprecated.

## Risks
The biggest risk is assuming this API is still active; the header explicitly warns it is obsolete. The event constants are also microarchitecture-specific, so misuse across CPU generations would yield meaningless counts.

## Test/Build Signals
Build signal is preserved header compatibility for old code. There is no direct build/use signal in the listed kernel sources because the syscall path is deprecated.
