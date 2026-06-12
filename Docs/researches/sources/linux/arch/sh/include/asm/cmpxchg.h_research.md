# Research: sources/linux/arch/sh/include/asm/cmpxchg.h

## Purpose
Selects the correct SH compare-exchange backend and exports the architecture `xchg` and `cmpxchg` entry points used by generic atomic code.

## Important APIs/Data Structures
- Primary callable routines include `__xchg_called_with_bad_pointer`, `__cmpxchg_called_with_bad_pointer`.
- Important macros and constants include `__ASM_SH_CMPXCHG_H`, `__arch_xchg(ptr, x, size)`, `arch_xchg(ptr,x)`, `arch_cmpxchg(ptr,o,n)`, `arch_cmpxchg_local(ptr, o, n)`.
- Direct include dependencies visible in the file are `<linux/compiler.h>`, `<linux/types.h>`, `<linux/cmpxchg-emu.h>`, `<asm/cmpxchg-grb.h>`, `<asm/cmpxchg-llsc.h>`, `<asm/cmpxchg-cas.h>`, `<asm/cmpxchg-irq.h>`, `<asm-generic/cmpxchg-local.h>`.

## Control Flow
- The file's executable flow is concentrated in `__xchg_called_with_bad_pointer`, `__cmpxchg_called_with_bad_pointer`, which are the main entry points other SH code reaches.
- Switch-based dispatch is present, so behavior changes by operand size, opcode, or configuration-selected operation type.

## Dependencies
- Direct include dependencies are `<linux/compiler.h>`, `<linux/types.h>`, `<linux/cmpxchg-emu.h>`, `<asm/cmpxchg-grb.h>`, `<asm/cmpxchg-llsc.h>`, `<asm/cmpxchg-cas.h>`, `<asm/cmpxchg-irq.h>`, `<asm-generic/cmpxchg-local.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_CPU_J2`, `CONFIG_CPU_SH4A`, `CONFIG_GUSA_RB`, `CONFIG_SMP`.
- Cross-file linkage is visible through extern declarations like `__xchg_called_with_bad_pointer`, `__cmpxchg_called_with_bad_pointer`.

## Integration Points
- This is the canonical atomic exchange surface seen by generic kernel atomics, locking, and refcount code on SH.
- Backend selection depends on CPU and configuration symbols, so architecture Kconfig choices directly change the generated primitive.

## Risks
- Atomic primitive bugs can break locking and refcounting in ways that only reproduce under contention or SMP configurations.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `__xchg_called_with_bad_pointer`, `__cmpxchg_called_with_bad_pointer`.
- Concurrency-heavy kernel paths, lock torture, and SMP stress are the relevant functional checks for these primitives.
- File shape signal: this header is 86 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
