# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/fifo/cgrp.c

## Purpose
This file implements FIFO channel groups and shared engine/virtual contexts. It tracks channel group lifetime, CGID allocation, per-engine contexts, and per-engine/per-VMM subcontexts.

## Important APIs and Data Structures
Exports are `nvkm_cgrp_new()`, `nvkm_cgrp_ref()`, `nvkm_cgrp_unref()`, `nvkm_cgrp_put()`, `nvkm_cgrp_vctx_get()`, and `nvkm_cgrp_vctx_put()`. Key structures are `nvkm_cgrp`, `nvkm_ectx`, `nvkm_vctx`, `nvkm_engn`, `nvkm_chan`, and `nvkm_vmm`.

## Control Flow
`nvkm_cgrp_new()` allocates and initializes a group, refs the VMM, optionally allocates a CGID from the runlist allocator, and initializes context lists. `nvkm_cgrp_vctx_get()` searches for an existing vctx by engine and VMM, otherwise creates an engine context first, then a vctx, increments MMU engine references, and invokes engine context constructors/binds. Put paths refcount and free contexts, GPU objects, VMM mappings, and list entries.

## Dependencies
The file depends on `cgrp.h`, channel/CHID/runlist/private FIFO headers, GPU object helpers, and MMU/VMM helpers.

## Integration Points
`chan.c` asks channel groups for channel contexts before binding engines. Generation `nvkm_engn_func` callbacks provide `ctor`, `ctor2`, and `bind` behavior for the hardware context payload.

## Risks
Reference counts and list membership are central. Failed context creation must unwind correctly. VMM engine reference increments must pair with decrements to keep TLB invalidation state correct. CGID release uses the group lock as the data lock.

## Test and Build Signals
Runtime signals include channel group creation/destruction, shared context reuse across channels, correct VMM mapping cleanup, no leaked CGIDs, and successful engine context binding on channel creation.
