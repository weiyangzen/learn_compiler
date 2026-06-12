# Research: sources/linux/kernel/dma.c

## Purpose
`dma.c` is the legacy ISA-style DMA channel allocator. It reserves and frees numbered DMA channels, exports the channel lock, and reports reserved channels through `/proc/dma` when procfs is enabled.

## Important APIs and Data Structures
- `DEFINE_SPINLOCK(dma_spin_lock)` exports the historical DMA spinlock.
- `request_dma(unsigned int dmanr, const char *device_id)` reserves a DMA channel.
- `free_dma(unsigned int dmanr)` releases a DMA channel.
- `struct dma_chan` stores a simple busy flag and device ID when `MAX_DMA_CHANNELS` is defined.
- `dma_chan_busy[]` holds per-channel state and reserves channel 4 for cascade.
- `proc_dma_show()` renders channel reservations or `No DMA`.

## Control Flow
When the architecture defines `MAX_DMA_CHANNELS`, `request_dma()` validates the channel number and atomically sets its `lock` field via `xchg()`. If the old value was nonzero, the channel is busy. `free_dma()` validates the channel, atomically clears the lock, and warns if the channel was already free. Without `MAX_DMA_CHANNELS`, requests fail with `-EINVAL` and frees are no-ops.

Procfs initialization creates `/proc/dma`, whose show callback iterates busy channels and prints their device IDs.

## Dependencies
This file depends on architecture `asm/dma.h` for `MAX_DMA_CHANNELS`, kernel export support, `xchg()`, procfs/seq_file, and initcall infrastructure.

## Integration Points
Legacy drivers call `request_dma()` and `free_dma()` directly. `/proc/dma` gives user-space observability for those reservations. The exported `dma_spin_lock` supports old low-level DMA programming sequences outside this allocator.

## Risks
The allocator is intentionally minimal: it tracks only a binary lock and device string. It does not refcount, does not validate device ownership on free, and warns rather than failing hard for double-free. The file is unrelated to modern DMA mapping APIs in `kernel/dma/`, which can be confusing during maintenance.

## Test/Build Signals
Build behavior depends on whether the architecture defines `MAX_DMA_CHANNELS` and whether `CONFIG_PROC_FS` is enabled. Runtime signals include successful channel reservation, `-EBUSY` for duplicate reservation, warnings on invalid/double free, and `/proc/dma` output.
