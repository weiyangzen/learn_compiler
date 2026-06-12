# Research: sources/libunwind/src/hppa/offsets.h

## Purpose
Defines fixed byte offsets into Linux HPPA `ucontext`, `sigcontext`, and real-time signal-frame layouts for use by assembly and fallback unwinding code.

## Important APIs/Data Structures
The file consists entirely of constants such as `LINUX_UC_MCONTEXT_OFF`, `LINUX_SC_GR_OFF`, `LINUX_SC_IAOQ_OFF`, and `LINUX_RT_SIGFRAME_UC_OFF`.

## Control Flow
No runtime logic. These constants parameterize `getcontext.S`, `setcontext.S`, and the signal-frame fallback path in `Gstep.c`.

## Dependencies
The header is standalone but semantically depends on the Linux HPPA userspace ABI.

## Integration Points
Any code that reads or writes raw saved contexts on HPPA Linux relies on these offsets being exact.

## Risks
This file is highly ABI-sensitive. If the kernel or libc context layout changes, every consumer silently reads or writes the wrong slots.

## Test/Build Signals
Assembly build success only proves syntax. Real validation requires signal-frame unwinding and context save/restore tests against the target runtime ABI.
