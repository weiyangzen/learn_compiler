# Research: sources/linux/arch/mips/lib/iomap_copy.c

## Purpose
- Implements 64-bit MMIO-to-memory bulk copy support for MIPS.

## Important APIs/Data Structures
- `__ioread64_copy(void *to, const void __iomem *from, size_t count)` is exported under GPL.

## Control Flow
- On 64-bit kernels it loops over `count` 64-bit quantities with `__raw_readq()`.
- On 32-bit kernels it falls back to `__ioread32_copy()` on twice as many 32-bit words.

## Dependencies
- Depends on generic Linux I/O-copy helpers and `CONFIG_64BIT`.

## Integration Points
- Provides an architecture implementation for drivers that need bulk reads from MMIO FIFOs or buffers.

## Risks
- The helper explicitly provides no ordering guarantee or post-copy barrier, so callers must enforce any required MMIO ordering themselves.

## Test/Build Signals
- Correct bulk MMIO data transfer on both 32-bit and 64-bit kernels is the validation signal.
