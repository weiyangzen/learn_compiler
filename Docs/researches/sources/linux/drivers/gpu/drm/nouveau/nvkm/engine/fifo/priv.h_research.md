# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/fifo/priv.h

## Purpose
Defines the private FIFO driver interface used by Nouveau FIFO implementations across GPU generations. It centralizes function-table contracts, shared helper declarations, chipset-specific exports, and user object constructors for channel and channel-group objects.

## Important APIs/Data Structures
`struct nvkm_fifo_func` is the key dispatch table. It includes lifecycle hooks, CHID/runqueue/runlist constructors, interrupt handlers, MMU fault decoding/recovery hooks, pause/start operations, nonstall event hooks, runlist/runqueue/engine function tables, and user-visible channel/group class descriptors. Nested structures describe MMU fault enum maps and user class/function pairs for channel groups and channels. The header also declares many generation-specific helpers such as `nv50_runl_update()`, `gk104_fifo_intr()`, `gv100_ectx_bind()`, `tu102_chan_doorbell_handle()`, and `ga100_*` function tables.

## Control Flow
There is no executable control flow in this header. It defines the cross-file call graph by declaring which constructor or function table each chipset file can reference. The generic FIFO constructor consumes an `nvkm_fifo_func`; individual chipset files populate the table and call `nvkm_fifo_new_()` or `r535_fifo_new()`.

## Dependencies
Includes public `engine/fifo.h` and `core/enum.h`; forward-declares FIFO internals such as `nvkm_cgrp`, `nvkm_chan`, `nvkm_engn`, `nvkm_runl`, and `nvkm_runq`. It relies on NVKM object, event, interrupt, and fault data types declared elsewhere in the driver tree.

## Integration Points
This is the primary integration surface between chipset-specific FIFO files and shared FIFO core code. It also connects FIFO to user APIs via `nvkm_uchan_new()` and `nvkm_ucgrp_new()`, to MMU fault handling through enum maps, and to graphics/compute/copy engines through `nvkm_engn_func` pointers.

## Risks
Because it exposes many generation-specific symbols, incompatible function-table combinations can compile but fail at runtime if a callback assumes newer hardware state. Optional callbacks must be checked before use by consumers. Changes to `struct nvkm_fifo_func` are high blast-radius because every chipset initializer depends on field ordering and meaning.

## Test/Build Signals
Build coverage is broad: any missing declaration, signature mismatch, or incompatible initializer should fail driver compilation. Runtime confidence comes from multiple chipset paths constructing FIFO engines with the expected callback sets and no null-callback dereferences in init, interrupt, runlist, or channel operations.
