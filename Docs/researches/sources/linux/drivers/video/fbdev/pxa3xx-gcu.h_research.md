# Research: sources/linux/drivers/video/fbdev/pxa3xx-gcu.h

## Purpose
`pxa3xx-gcu.h` defines the userspace-visible ABI for the PXA3xx Graphics Controller Unit misc driver. It describes the shared DMA page layout, command buffer sizing, ABI magic, and ioctl numbers used by `pxa3xx-gcu.c`.

## Important APIs/Data Structures
- `PXA3XX_GCU_BUFFER_WORDS` sizes the shared ring buffer as nearly 256 KiB of 32-bit words.
- `PXA3XX_GCU_SHARED_MAGIC` identifies the current shared-memory ABI and must change if ABI compatibility breaks.
- `PXA3XX_GCU_BATCH_WORDS` limits each submitted batch buffer to 8192 words.
- `struct pxa3xx_gcu_shared` contains the userspace-mapped ring `buffer`, `hw_running`, physical ring address, command/stat counters, idle/free wait counters, interrupt/idle counters, and `magic`.
- `PXA3XX_GCU_IOCTL_RESET` resets shared/hardware state.
- `PXA3XX_GCU_IOCTL_WAIT_IDLE` waits for the hardware to become idle.

## Control Flow
- This header has no runtime flow.
- In `pxa3xx-gcu.c`, probe allocates a page-aligned coherent instance of `struct pxa3xx_gcu_shared`, reset initializes `buffer_phys` and `magic`, write/IRQ paths update counters and `hw_running`, and mmap exposes it to userspace.

## Dependencies
- Includes `<linux/types.h>` for fixed-width integer and bool types.
- Ioctl macros rely on `_IO()` being available from including C files or userspace equivalents.

## Integration Points
- Shared between kernel driver code and userspace clients that submit GCU work.
- Any userspace component must validate `magic`, use `buffer_phys` for indirect command setup expectations, and honor batch size limits.
- Ioctls are consumed by `pxa3xx_gcu_ioctl()` in `pxa3xx-gcu.c`.

## Risks
- The ABI exposes kernel-chosen physical addresses and mutable stats/state to userspace.
- Struct layout depends on kernel C type sizes/alignment, especially `bool` and `unsigned long`, so cross-ABI userspace compatibility needs care.
- The comment says to increment `PXA3XX_GCU_SHARED_MAGIC` when breaking ABI, but there is no compile-time enforcement.

## Test/Build Signals
- Compile tests should include this header from the kernel driver and any userspace ABI consumer.
- ABI tests should confirm `sizeof(struct pxa3xx_gcu_shared)` and mmap size expectations match `SHARED_SIZE` in the C file.
- Runtime userspace should reject unexpected `magic` and verify reset/idle ioctls match the defined command numbers.
