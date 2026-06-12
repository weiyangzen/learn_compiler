# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/fifo/chan.h

## Purpose
This header defines the shared FIFO channel function-table contract and channel context APIs.

## Important APIs and Data Structures
It declares `nvkm_cctx`, `nvkm_chan_func`, nested function tables for instance memory, USERD, and RAMFC, plus all shared channel lifecycle and lookup APIs. It also exposes `nvkm_chan_event`.

## Control Flow
There is no executable logic. The nested function pointers determine which operations `chan.c` invokes during creation, binding, start/stop, preemption, and doorbell lookup.

## Dependencies
The header includes `<engine/fifo.h>` and forward declares DMA objects, engines, and runlists.

## Integration Points
All generation FIFO files instantiate `nvkm_chan_func` values using this contract. Channel user object code and interrupt paths use the declared lifecycle/lookup functions.

## Risks
The structure encodes hardware requirements such as VMM presence, USERD bar type, RAMFC ctxdma, allowed device mask, and privilege support. Incorrect table values can make `nvkm_chan_new_()` accept invalid channels or reject valid ones.

## Test and Build Signals
Build success across all generation files is the main signal. Runtime signals include correct channel creation validation and generation callbacks being called in expected order.
