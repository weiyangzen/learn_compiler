# Research: sources/linux/arch/sh/include/asm/futex.h

## Purpose
Selects the SH futex backend and provides the arch-level in-user atomic update wrapper used by generic futex code.

## Important APIs/Data Structures
- Primary callable routines include `futex_atomic_cmpxchg_inatomic`, `arch_futex_atomic_op_inuser`.
- Important macros and constants include `__ASM_SH_FUTEX_H`.
- Direct include dependencies visible in the file are `<linux/futex.h>`, `<linux/uaccess.h>`, `<asm/errno.h>`, `<asm/futex-irq.h>`, `<asm/futex-cas.h>`, `<asm/futex-llsc.h>`.

## Control Flow
- The file's executable flow is concentrated in `futex_atomic_cmpxchg_inatomic`, `arch_futex_atomic_op_inuser`, which are the main entry points other SH code reaches.
- Switch-based dispatch is present, so behavior changes by operand size, opcode, or configuration-selected operation type.
- The implementation contains retry or iteration constructs, which is typical for atomic-update loops, copy helpers, or scan-style primitives.

## Dependencies
- Direct include dependencies are `<linux/futex.h>`, `<linux/uaccess.h>`, `<asm/errno.h>`, `<asm/futex-irq.h>`, `<asm/futex-cas.h>`, `<asm/futex-llsc.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_CPU_J2`, `CONFIG_CPU_SH4A`, `CONFIG_SMP`.

## Integration Points
- Generic futex code calls the helpers here to perform in-user atomic operations with SH fault handling and backend selection.
- The chosen futex backend must stay aligned with the selected cmpxchg or interrupt-masking strategy for the target CPU.

## Risks
- Futex atomic update bugs surface as rare userspace deadlocks, livelocks, or incorrect wake/sleep behavior.
- Configuration guards include hard build-time failure paths, so unsupported CPU combinations surface as compile errors instead of degraded runtime behavior.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `futex_atomic_cmpxchg_inatomic`, `arch_futex_atomic_op_inuser`.
- Userspace futex tests and contention-heavy synchronization workloads are the most relevant behavioral checks.
- File shape signal: this header is 72 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
