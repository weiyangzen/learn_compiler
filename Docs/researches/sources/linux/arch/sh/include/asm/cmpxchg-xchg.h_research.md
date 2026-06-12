# Research: sources/linux/arch/sh/include/asm/cmpxchg-xchg.h

## Purpose
Provides exchange helpers layered on the selected compare-exchange primitive and type-size dispatch.

## Important APIs/Data Structures
- Primary callable routines include `__xchg_cmpxchg`.
- Important macros and constants include `__ASM_SH_CMPXCHG_XCHG_H`.
- Direct include dependencies visible in the file are `<linux/bits.h>`, `<linux/compiler.h>`, `<asm/byteorder.h>`.

## Control Flow
- The file's executable flow is concentrated in `__xchg_cmpxchg`, which are the main entry points other SH code reaches.
- The implementation contains retry or iteration constructs, which is typical for atomic-update loops, copy helpers, or scan-style primitives.

## Dependencies
- Direct include dependencies are `<linux/bits.h>`, `<linux/compiler.h>`, `<asm/byteorder.h>`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- Generic atomics, locking, and refcount code inherit the semantics selected here through the standard architecture cmpxchg hooks.

## Risks
- Atomic primitive bugs can break locking and refcounting in ways that only reproduce under contention or SMP configurations.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `__xchg_cmpxchg`.
- Concurrency-heavy kernel paths, lock torture, and SMP stress are the relevant functional checks for these primitives.
- File shape signal: this header is 50 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
