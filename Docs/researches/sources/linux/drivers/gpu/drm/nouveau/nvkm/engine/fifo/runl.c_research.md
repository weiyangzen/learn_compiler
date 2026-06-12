# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/fifo/runl.c

## Purpose
Implements shared runlist management for FIFO engines: runlist construction/destruction, engine attachment, channel/group lookup, runlist update gating, blocking/allowing scheduling, preempt waits, and recovery scheduling for errored channel groups or engines.

## Important APIs/Data Structures
Exports `nvkm_runl_new()`, `nvkm_runl_del()`, `nvkm_runl_add()`, `nvkm_runl_get()`, `nvkm_runl_fini()`, `nvkm_runl_block()`, `nvkm_runl_allow()`, `nvkm_runl_update_locked()`, `nvkm_runl_update_pending()`, `nvkm_runl_preempt_wait()`, `nvkm_runl_rc_cgrp()`, `nvkm_runl_rc_engn()`, and CHID/CGID lookup helpers. `struct nvkm_runl` tracks engines, runqueues, channel groups, CHID allocators, memory backing, changed/recovery atomics, and a work item. `struct nvkm_engn` instances represent FIFO-visible engines attached to a runlist.

## Control Flow
Recovery begins when a channel group or engine schedules RC. The runlist is blocked, optional preempt is triggered, `rc_pending` increments, and `nvkm_runl_work()` runs under `runl->mutex`. Recovery removes errored channels from the runlist, waits for PBDMAs to idle when preempt support exists, resets engines still running recovered groups, submits a runlist update, clears fault state if supported, allows the runlist again, and waits for completion. Normal updates call `nvkm_runl_update_locked()`, which consumes `changed` and optionally waits. Lookup helpers acquire CHID/CGID locks, then return objects with their group locks held for safe inspection.

## Dependencies
Depends on `runl.h`, channel/group/chid headers, FIFO private declarations, runqueue operations, GPU object support, timer wait macros, and TOP fault ID lookup. It calls engine reset and per-generation runlist/runqueue callbacks through function tables.

## Integration Points
FIFO interrupt handlers and engine MMU/context timeout handlers schedule recovery through this file. Channel insertion/removal code marks runlists changed and relies on `nvkm_runl_update_locked()`. Per-generation files provide the actual hardware callbacks for update, wait, pending, block, allow, preempt, and fault clearing.

## Risks
Lock ordering is critical: CHID locks, channel-group locks, FIFO spinlocks, and runlist mutexes interact. Recovery resets engines, which is intentionally broad and may be disruptive. Callback optionality varies by generation; missing `block`, `allow`, `preempt`, or `idle` behavior changes recovery semantics. Timeout waits can leave runlist state partially recovered.

## Test/Build Signals
Build requires all referenced channel/group/runqueue helpers and function-table types. Runtime signals include successful channel-group lookup from engine context IDs, runlist updates after channel changes, preempt waits completing, and recovery removing errored channels without deadlocks or repeated RC scheduling.
