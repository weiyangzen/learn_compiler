# Research: sources/linux/arch/powerpc/include/asm/current.h

## Purpose
Provides the architecture-specific mechanism for obtaining the current task pointer.

## Important APIs/data structures
On PPC64, `get_current()` loads `paca_struct.__current` from r13-relative PACA storage and `current` is defined as that helper. On 32-bit PowerPC, `current` is a register variable bound to `r2`.

## Control flow
Runtime lookup differs by word size: PPC64 performs an inline assembly load from the PACA, while PPC32 relies on a dedicated callee-preserved register convention.

## Dependencies
Depends on `linux/stddef.h` and `asm/paca.h` for PPC64, plus the ABI convention that r13 points to PACA or r2 holds `current`.

## Integration points
This header underpins essentially all task-context access in kernel code.

## Risks
The mechanism is ABI-critical and invisible to most callers. Any mismatch between assembly conventions and this header would corrupt task lookup globally.

## Test/build signals
Build signals are broad successful inclusion. Runtime confidence comes from normal task scheduling, syscall handling, and per-task state access on both PPC32 and PPC64.
