# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/fifo/base.c

## Purpose
This file implements the shared FIFO engine lifecycle and class exposure. It manages runlist/runqueue creation, channel ID allocators, interrupt registration, nonstall events, USERD BAR1 allocation, engine info queries, and construction/destruction.

## Important APIs and Data Structures
Exports include `nvkm_fifo_new_()`, `nvkm_fifo_ctxsw_in_progress()`, `nvkm_fifo_pause()`, `nvkm_fifo_start()`, and `nvkm_fifo_fault()`. Important structures are `nvkm_fifo`, `nvkm_fifo_func`, `nvkm_runl`, `nvkm_runq`, `nvkm_engn`, `nvkm_chid`, and `nvkm_engine_func`.

## Control Flow
Construction allocates `nvkm_fifo`, initializes lists/locks/timeouts, and calls `nvkm_engine_ctor()`. Oneinit creates global CHID/CGID allocators when requested, creates runqueues, calls the generation runlist constructor, registers interrupts and nonstall events, and allocates shared USERD memory when the channel function needs BAR1-backed USERD. Init initializes PBDMAs/runqueues/runlists, calls generation init, and enables interrupts. Fini blocks interrupts and finalizes runlists. Dtor tears down BAR1 mappings, runlists, runqueues, ID allocators, events, locks, and generation resources.

## Dependencies
The file depends on FIFO private headers, GPU object/memory helpers, BAR1 VMM, MC interrupts, MMU, and NVIF device info constants.

## Integration Points
Generation files provide `nvkm_fifo_func` tables consumed here. User channel/group class creation routes to `nvkm_uchan_new()` or `nvkm_ucgrp_new()` based on the class entry selected.

## Risks
Lifecycle ordering is important: ID allocators and runlists must exist before USERD allocation and interrupt handling. USERD BAR1 mapping assumes `fifo->chid` is available. Info queries call `nvkm_subdev_oneinit()` and can expose partially initialized runlist state if setup fails.

## Test and Build Signals
Signals include successful FIFO oneinit/init/fini/dtor, correct class enumeration, valid `NV_DEVICE_HOST_*` info answers, working interrupts/nonstall events, and no leaks in USERD/BAR1 mappings.
