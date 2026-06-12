# Research: sources/linux/include/vdso/processor.h

## Purpose
This header imports architecture-specific processor helpers for generic vDSO code.

## Important APIs/Data Structures
It does not define its own structures. It exposes whatever `<asm/vdso/processor.h>` provides, most importantly low-level helpers such as `cpu_relax()` used by generic vDSO spin loops.

## Control Flow
Generic vDSO helper code calls architecture processor primitives during busy-wait loops, especially while waiting for VVAR sequence counters to become stable.

## Dependencies
It depends entirely on `<asm/vdso/processor.h>`.

## Integration Points
It integrates with `vdso/helpers.h` and any generic vDSO code that needs architecture-safe pause/relax behavior.

## Risks
Missing or inappropriate architecture relax primitives can hurt performance or power while spinning on timekeeping updates.

## Test/Build Signals
Signals include per-architecture vDSO compilation and correct behavior of sequence-counter wait loops.
