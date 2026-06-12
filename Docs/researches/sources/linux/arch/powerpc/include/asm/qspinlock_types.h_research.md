# Research: sources/linux/arch/powerpc/include/asm/qspinlock_types.h

## Purpose
Defines the PowerPC-specific packed lock word and bit allocation used by queued spinlocks.

## Important APIs/data structures
The main type is `arch_spinlock_t`, a `u32`-backed union that exposes the whole lock value and an endian-aware `locked` halfword. The header also defines initialization (`__ARCH_SPIN_LOCK_UNLOCKED`) and the `_Q_*` bit offsets, widths, masks, and compile-time CPU-count limits for the locked bit, owner CPU, sleepy bit, must-queue bit, and queued-tail CPU.

## Control flow
There is no executable code here; the control logic lives in `qspinlock.h` and its slowpath implementation. This file supplies the exact layout those algorithms read, modify, and test.

## Dependencies
It depends on Linux integer types and byte-order selection. The compile-time `CONFIG_NR_CPUS` checks are part of the dependency contract because they reject unsupported lock-word layouts at build time.

## Integration points
This is the data-layout half of the PowerPC qspinlock implementation. Every inline asm acquisition or unlock path in `qspinlock.h` depends on these offsets and masks being stable.

## Risks
The lock word is densely packed, so changing bit widths or offsets requires synchronized updates everywhere the lock is manipulated. Endianness is also significant because the fast unlock path targets the `locked` halfword directly.

## Test/build signals
The strongest build signal is the compile-time rejection when `CONFIG_NR_CPUS` exceeds the representable owner or tail fields. Runtime confidence comes indirectly from all queued spinlock operations functioning correctly under contention on both little-endian and big-endian PowerPC builds.
