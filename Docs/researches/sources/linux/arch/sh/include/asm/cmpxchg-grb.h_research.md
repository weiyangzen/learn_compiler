# Research: sources/linux/arch/sh/include/asm/cmpxchg-grb.h

## Purpose
Implements cmpxchg through GUSA restart-block rules so user-mode atomic sequences remain restart-safe on SH processors that use that ABI trick.

## Important APIs/Data Structures
- Important macros and constants include `__ASM_SH_CMPXCHG_GRB_H`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.
- Inline or out-of-line assembly sequences are part of the control path, so register conventions and exception-table annotations matter as much as C structure.

## Dependencies
- The file has no direct `#include` lines, so its dependencies are mostly implicit through assembler context, surrounding architecture headers, or external declarations.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- Generic atomics, locking, and refcount code inherit the semantics selected here through the standard architecture cmpxchg hooks.

## Risks
- Atomic primitive bugs can break locking and refcounting in ways that only reproduce under contention or SMP configurations.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `__ASM_SH_CMPXCHG_GRB_H` without falling back to generic definitions.
- Concurrency-heavy kernel paths, lock torture, and SMP stress are the relevant functional checks for these primitives.
- File shape signal: this header is 95 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
