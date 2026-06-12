# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/core507d.c

## Purpose
This file implements the original 507d NV50 display core channel behavior and the shared constructor used by later core generations. It handles core updates, notifier setup/waiting, capability reads, initialization, and DMA channel allocation.

## Important APIs/Data Structures
- `core507d_update()` emits core update methods with optional notifier programming and base/overlay interlocks.
- `core507d_ntfy_init()` and `core507d_ntfy_wait_done()` manage core completion notifier state.
- `core507d_read_caps()` and `core507d_caps_init()` request and wait for capability data.
- `core507d_init()` binds the notifier context DMA.
- `core507d` is the function table with 507d head/output implementations.
- `core507d_new_()` is the shared allocator used by many later core files.

## Control Flow
Core initialization creates a DMA channel, binds notifier DMA, optionally reads capabilities, and later performs commits through `core507d_update()`. Updates can enable a notifier, send an `UPDATE` method with interlock bits, disable notification, and kick the push buffer.

## Dependencies
The file depends on NVIF display channel creation, push buffer and timer helpers, nouveau BO notifier macros, NV507D class method definitions, and head/output function tables declared elsewhere.

## Integration Points
Older core implementations use this function table directly or wrap its constructor and helpers. Display commit code calls `core->func->update()` and notifier hooks through `struct nv50_core_func`.

## Risks
Notifier waits use a 2-second polling timeout and assume notifier BO layout matches NV507D definitions. Interlock fields only include base and overlay classes; newer generations override update behavior for cursor/window interlocks. Capability timeout logs an error but returns zero after logging.

## Test/Build Signals
Signals include successful core DMA allocation, notifier completion after updates, capability notifier completion, and stable modesets using 507d heads and outputs.
