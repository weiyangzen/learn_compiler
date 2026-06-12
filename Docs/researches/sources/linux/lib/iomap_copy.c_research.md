# Research: sources/linux/lib/iomap_copy.c

## Purpose
This file implements generic raw copy helpers for moving aligned 32-bit and 64-bit quantities between normal kernel memory and MMIO space. It is a fallback library for architectures that do not provide specialized versions.

## Important APIs and Data Structures
- `__iowrite32_copy()` copies an array of 32-bit units from kernel memory to MMIO.
- `__ioread32_copy()` copies 32-bit units from MMIO to kernel memory.
- `__iowrite64_copy()` copies 64-bit units on 64-bit builds, or delegates to two 32-bit writes per entry on 32-bit builds.
- All helpers operate on `void __iomem *`, normal kernel pointers, and `size_t count` measured in units rather than bytes.

## Control Flow
The write helpers cast source and destination pointers to `u32` or `u64` typed pointers, compute an end pointer, then loop until all units have been transferred with `__raw_writel()` or `__raw_writeq()`. The read helper mirrors this pattern using `__raw_readl()`. The 64-bit write helper falls back to `__iowrite32_copy(to, from, count * 2)` when `CONFIG_64BIT` is not enabled.

## Dependencies
The implementation depends on `<linux/io.h>` for raw MMIO accessors and `<linux/export.h>` for `EXPORT_SYMBOL_GPL`. `CONFIG_64BIT` controls whether 64-bit raw writes are used.

## Integration Points
Architecture and driver code use these helpers through the common I/O API for bulk register or device-memory transfers. Architectures may define `__iowrite32_copy` or `__iowrite64_copy` before this file is compiled to bypass the generic implementation.

## Risks
The helpers require the caller to provide correctly aligned pointers and counts; the file does not validate alignment. The comments explicitly state that ordering is not guaranteed and no memory barrier is performed, so callers must add barriers if device semantics require ordering. Raw access means endian and accessor ordering semantics are intentionally minimal.

## Test/Build Signals
Build-time signals are the `#ifndef` fallback guards and `CONFIG_64BIT` path. Runtime behavior is normally validated indirectly by drivers using bulk MMIO copies; there are no local self-tests in this file.
