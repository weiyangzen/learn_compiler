# Research: sources/linux/sound/synth/util_mem.c

## Purpose
Provides a small generic allocator for soundcard memory regions. It tracks allocated blocks by offset and size inside a fixed-size memory header.

## Important APIs/data structures
Exports `snd_util_memhdr_new`, `snd_util_memhdr_free`, `snd_util_mem_alloc`, `snd_util_mem_free`, `snd_util_mem_avail`, plus unlocked helpers `__snd_util_mem_alloc`, `__snd_util_mem_free`, and `__snd_util_memblk_new`. Data structures come from `sound/util_mem.h`: `struct snd_util_memhdr` and `struct snd_util_memblk`.

## Control flow
Header creation initializes size, mutex, and block list. Allocation rounds sizes to word alignment, scans the sorted block list for the first gap, and inserts a new block after the previous list node. Free removes the block and updates accounting. Header free walks and releases all blocks.

## Dependencies
Uses Linux mutex/list/slab/module APIs and ALSA `snd_BUG_ON` diagnostics. Consumers must provide any extra block payload via `hdr->block_extra_size`.

## Integration points
Used by synth/sample loaders such as the soundfont layer to reserve hardware or emulated sample memory and attach driver-specific metadata after each block.

## Risks
Unlocked helpers require external serialization. The allocator is first-fit and does not compact, so fragmentation can prevent large allocations despite total free space. Callers must not double-free blocks or pass blocks from another header.

## Test/build signals
Module export linkage is the primary build signal. Runtime signals are correct `used/nblocks` accounting, successful odd-sized allocations after alignment, and no leaked blocks after `snd_util_memhdr_free`.
