# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/fifo/chan.c

## Purpose
This file implements shared FIFO channel lifecycle and channel-context handling. It validates channel creation arguments, allocates instance/USERD/push objects, joins channel groups, manages runlist insertion/removal, and handles block/allow/error/preempt operations.

## Important APIs and Data Structures
Exports include `nvkm_chan_new_()`, `nvkm_chan_del()`, `nvkm_chan_insert()`, `nvkm_chan_remove()`, `nvkm_chan_block()`, `nvkm_chan_allow()`, `nvkm_chan_error()`, `nvkm_chan_preempt()`, `nvkm_chan_get_inst()`, `nvkm_chan_get_chid()`, and channel context helpers. Key structures are `nvkm_chan`, `nvkm_chan_func`, `nvkm_cgrp`, `nvkm_cctx`, `nvkm_vctx`, and `nvkm_dmaobj`.

## Control Flow
Creation validates runqueue, VMM, USERD, DMA object, device mask, and privilege requirements against the channel function table. It creates or refs a channel group, allocates an instance block, joins VMM if required, binds push DMA when required, allocates a CHID, maps USERD, clears USERD, and writes RAMFC. Insert/remove update runlist and group lists under the runlist mutex. Error handling marks a channel errored, blocks it, optionally preempts, and notifies the CHID event.

## Dependencies
The file depends on channel, CHID, channel group, runlist, private FIFO headers, RAMHT, MMU/VMM, DMA object binding, and NVIF channel ABI definitions.

## Integration Points
Generation files provide `nvkm_chan_func` tables for RAMFC/USERD/start/stop/preempt behavior. Interrupt handlers locate channels through `nvkm_chan_get_inst()` or `nvkm_chan_get_chid()`.

## Risks
Argument validation is dense and easy to misread, especially boolean comparisons for required VMM/USERD/DMA objects. Partial creation failures rely on later `nvkm_chan_del()` cleanup by callers. Locking spans runlist mutexes, channel spinlocks, and channel group mutexes.

## Test and Build Signals
Signals include successful channel creation/destruction, runlist updates after insert/remove, correct USERD mapping bounds, channel error events, preempt completion, and no leaked CHIDs or VMM refs after failures.
