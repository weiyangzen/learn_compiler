# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_buffer.c

## Purpose
This file builds and patches the kernel-side Etnaviv ring command buffer used to initialize the GPU front end, switch pipes and MMU contexts, append user command buffers, signal events, and flush caches.

## Important APIs/Data Structures
Exported local APIs are `etnaviv_buffer_init`, `etnaviv_buffer_config_mmuv2`, `etnaviv_buffer_config_pta`, `etnaviv_buffer_end`, `etnaviv_sync_point_queue`, and `etnaviv_buffer_queue`. The core state is `struct etnaviv_gpu` with `buffer`, `exec_state`, `mmu_context`, `flush_seq`, feature identity, `fe_waitcycles`, and `lock`; and `struct etnaviv_cmdbuf` with virtual address, GPU VA mapping, size, and current `user_size`.

## Control Flow
Initialization resets the ring offset, optionally emits the PPU flop-reset sequence, then writes a wait-link loop. Queueing computes whether the submit requires pipe switching, MMU context switching, or MMU flush, reserves contiguous ring space with wrapping, emits maintenance commands, links to the submitted command buffer, appends the return path with cache flushes, event generation, wait, and self-link, then atomically replaces the previous wait with a link to start execution. End and sync-point paths similarly reserve return space and patch the previous wait command.

## Dependencies
The file depends on local command-buffer helpers, GPU/MMU/GEM definitions, generated command and state XML macros, BLT state macros, and flop-reset helpers. It assumes callers hold `gpu->lock` and that command buffers are mapped in the active MMU context.

## Integration Points
GPU initialization uses `etnaviv_buffer_init` and MMU config helpers. Submit scheduling calls `etnaviv_buffer_queue` to splice user command buffers into the kernel ring. Hang recovery or shutdown uses `etnaviv_buffer_end`. Sync-point handling uses `etnaviv_sync_point_queue` to pause and signal events.

## Risks
This file patches command words while the GPU may be reading the wait-link, so memory ordering in `etnaviv_buffer_replace_wait` is critical. Miscomputed prefetch dwords, wrong MMU context when computing addresses, insufficient cache flushes, or incorrect BLT feature gating can hang the GPU. Ring wrapping must preserve contiguous command sequences.

## Test/Build Signals
Build signals include generated XML macro availability and local MMU helper linkage. Runtime signals include successful GPU init, command submission completion events, correct pipe/MMU context switching, debug ring dumps under `DRM_UT_DRIVER`, and absence of front-end hangs around wait-link replacement.
