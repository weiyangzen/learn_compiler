# Research: sources/linux/sound/core/pcm_memory.c

## Purpose

`pcm_memory.c` manages ALSA PCM DMA buffer preallocation, dynamic allocation, accounting, procfs tuning, and managed-buffer setup. It lets drivers reserve DMA memory at PCM initialization time or opt into PCM-core-managed allocation around `hw_params` and `hw_free`.

## Important APIs/Data Structures

- Module parameters:
  - `preallocate_dma` controls whether preallocation is attempted for initialized PCM devices.
  - `maximum_substreams` limits how many substreams receive preallocated memory.
  - `max_alloc_per_card` caps total PCM allocation bytes per card.
- `do_alloc_pages()` reserves per-card allocation budget under `card->memory_mutex`, chooses DMA direction by stream, calls `snd_dma_alloc_dir_pages()`, and corrects accounting for actual allocation size.
- `do_free_pages()` releases a `struct snd_dma_buffer` and decrements card accounting.
- `preallocate_pcm_pages()` tries a requested size, optionally falls back by halving down to `snd_minimum_buffer`, and records allocation failure.
- Public helpers include `snd_pcm_lib_preallocate_free()`, `snd_pcm_lib_preallocate_free_for_all()`, `snd_pcm_lib_preallocate_pages()`, `snd_pcm_lib_preallocate_pages_for_all()`, `snd_pcm_set_managed_buffer()`, `snd_pcm_set_managed_buffer_all()`, `snd_pcm_lib_malloc_pages()`, and `snd_pcm_lib_free_pages()`.
- Procfs helpers under `CONFIG_SND_VERBOSE_PROCFS` expose `prealloc` and `prealloc_max` entries per substream and allow changing preallocation while the substream is not open.

## Control Flow

Drivers call a preallocation or managed-buffer setup helper during PCM device construction. `preallocate_pages()` stores the DMA device type/device on `substream->dma_buffer`, optionally allocates memory, sets `buffer_bytes_max`, stores `dma_max`, creates procfs entries when allowed, and marks `managed_buffer_alloc` for managed mode.

When `pcm_native.c` handles `hw_params` for a managed buffer, it calls `snd_pcm_lib_malloc_pages()`. That function reuses an existing runtime buffer if large enough, reuses the substream's preallocated buffer if possible, or allocates a fresh `snd_dma_buffer`; it then binds the selected buffer with `snd_pcm_set_runtime_buffer()` and sets `runtime->dma_bytes`. `snd_pcm_lib_free_pages()` releases only dynamically allocated runtime buffers and detaches the runtime buffer.

Procfs writes allocate a replacement buffer before freeing the old one, reject changes while `substream->runtime` exists, and update `buffer_bytes_max` based on the requested size or unlimited mode.

## Dependencies

This file depends on Linux DMA mapping helpers, `sound/core.h`, `sound/pcm.h`, `sound/info.h`, and `pcm_local.h`. It relies on `struct snd_card` allocation accounting fields and `memory_mutex`, `struct snd_pcm_substream` DMA metadata, and `snd_dma_alloc_dir_pages()`, `snd_dma_free_pages()`, and `snd_pcm_set_runtime_buffer()` from ALSA/DMA support code.

## Integration Points

- `pcm_native.c` calls `snd_pcm_lib_malloc_pages()` and `snd_pcm_lib_free_pages()` for managed buffers around hardware-parameter setup and free.
- Low-level drivers call preallocation helpers during PCM construction or managed-buffer helpers to delegate allocation to the core.
- `pcm_lib.c` and mmap/data-copy paths consume the `runtime->dma_area`, `runtime->dma_bytes`, and `snd_pcm_get_dma_buf()` state that this file establishes.
- Procfs integration exposes runtime-adjustable preallocation controls under the substream proc root when verbose procfs is enabled.

## Risks

- Allocation accounting is optimistic before the DMA allocation call and must be corrected on both actual-size changes and failures; missing a rollback would leak card allocation quota.
- Fixed preallocation mode (`dma_max == 0`) intentionally refuses larger dynamic allocations, which can surprise callers that expect fallback allocation.
- Procfs changes are serialized by `pcm->open_mutex`, but stale users of old DMA buffers would be dangerous if the runtime-open check were bypassed.
- `buffer_bytes_max` can become `UINT_MAX` when procfs size is set to zero, so constraint code must still apply hardware and card allocation limits.
- Managed allocation sets `runtime->buffer_changed`; drivers that rely on buffer identity must honor it in `hw_params`.

## Test/Build Signals

Build coverage should include `CONFIG_SND_VERBOSE_PROCFS` enabled and disabled. Runtime signals include correct card `total_pcm_alloc_bytes` after allocation failure, preallocation fallback to smaller sizes under memory pressure, fixed-size allocation returning `-ENOMEM` for too-large requests, managed allocation/free across repeated `hw_params` and `hw_free`, and procfs `prealloc` writes rejecting open substreams while accepting valid closed-substream sizes.
