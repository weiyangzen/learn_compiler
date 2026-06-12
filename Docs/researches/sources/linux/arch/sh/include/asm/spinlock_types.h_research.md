# Research: sources/linux/arch/sh/include/asm/spinlock_types.h

## Purpose
Defines SH raw spinlock and rwlock storage types.

## Important APIs/Data Structures
- Important macros and constants include `__ASM_SH_SPINLOCK_TYPES_H`, `__ARCH_SPIN_LOCK_UNLOCKED`, `RW_LOCK_BIAS`, `__ARCH_RW_LOCK_UNLOCKED`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- The file has no direct `#include` lines, so its dependencies are mostly implicit through assembler context, surrounding architecture headers, or external declarations.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- Locking primitives here sit under much of the kernel concurrency stack whenever SH SMP-capable builds are enabled.

## Risks
- Locking bugs can deadlock the kernel or violate memory ordering, especially on SMP-capable SH variants.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `__ASM_SH_SPINLOCK_TYPES_H`, `__ARCH_SPIN_LOCK_UNLOCKED`, `RW_LOCK_BIAS`, `__ARCH_RW_LOCK_UNLOCKED` without falling back to generic definitions.
- File shape signal: this header is 22 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
