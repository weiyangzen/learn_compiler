# Research: sources/linux/arch/arm/kernel/io.c

## Purpose
Provides generic ARM MMIO helpers for atomic read-modify-write and simple bytewise I/O memory copies/fills.

## Important APIs/Data Structures
Exports `atomic_io_modify_relaxed`, `atomic_io_modify`, `_memcpy_fromio`, `_memcpy_toio`, and `_memset_io`. Uses a private raw spinlock `__io_lock` plus standard `readl*`/`writel*` and `readb`/`writeb` primitives.

## Control Flow
The atomic modify helpers serialize all MMIO updates under a single lock, mask and merge the requested bits, then write back either relaxed or ordered values. The memory copy/fill helpers perform straightforward byte loops over I/O space.

## Dependencies
Depends on generic Linux I/O primitives and raw spinlocks.

## Integration Points
Offers shared low-level helpers to unrelated subsystems that must safely coordinate updates to common registers or perform fallback I/O-memory copies.

## Risks
The single global lock serializes all callers and may be a scalability bottleneck, but it avoids races. The bytewise copy/fill helpers are simple and portable, not optimized.

## Test/Build Signals
There are no direct tests in the file. Correct device register updates and MMIO copy behavior are runtime validation signals.
