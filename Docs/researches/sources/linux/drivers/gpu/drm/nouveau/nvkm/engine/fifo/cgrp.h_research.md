# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/fifo/cgrp.h

## Purpose
This header defines FIFO channel group data structures, context objects, APIs, iteration helpers, and logging macros.

## Important APIs and Data Structures
Important structures are `nvkm_vctx`, `nvkm_ectx`, and `nvkm_cgrp`. It declares channel group creation/refcount APIs, vctx get/put APIs, and `nvkm_cgrp_put()`. It also defines RC state constants `NVKM_CGRP_RC_NONE`, `PENDING`, and `RUNNING`.

## Control Flow
There is no executable flow. The definitions shape how `cgrp.c`, `chan.c`, and generation runlist code share channel group state.

## Dependencies
The header includes core OS definitions and forward declares `nvkm_chan` and `nvkm_client`.

## Integration Points
Generation FIFO files populate `nvkm_cgrp_func` with optional preemption support. Channel and recovery code use the list helpers and RC state fields.

## Risks
Structure layout is widely shared across FIFO files. Changing fields or lock semantics requires coordinated updates. The `lock` comment documents IRQ handler lookup protection and must be respected.

## Test and Build Signals
Build success across all FIFO sources is the direct signal. Runtime signals come from channel group allocation, preemption, and recovery paths using the declared fields correctly.
