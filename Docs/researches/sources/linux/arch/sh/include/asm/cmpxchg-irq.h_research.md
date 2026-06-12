# Research: sources/linux/arch/sh/include/asm/cmpxchg-irq.h

## Purpose
Provides interrupt-masked exchange and compare-exchange fallbacks for CPUs without LL/SC or CAS support.

## Important APIs/Data Structures
- Important macros and constants include `__ASM_SH_CMPXCHG_IRQ_H`.
- Direct include dependencies visible in the file are `<linux/irqflags.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- Direct include dependencies are `<linux/irqflags.h>`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- Generic atomics, locking, and refcount code inherit the semantics selected here through the standard architecture cmpxchg hooks.

## Risks
- Atomic primitive bugs can break locking and refcounting in ways that only reproduce under contention or SMP configurations.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `__ASM_SH_CMPXCHG_IRQ_H` without falling back to generic definitions.
- Concurrency-heavy kernel paths, lock torture, and SMP stress are the relevant functional checks for these primitives.
- File shape signal: this header is 54 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
