# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/disp/chan.h

## Purpose
This header defines the shared display-channel contract used by the nouveau display engine. It describes channel state, chip-specific function hooks, user-class descriptors, and method-list debug metadata.

## Important APIs/Data Structures
- `struct nvkm_disp_chan` stores the channel function table, method table, display pointer, control/user channel ids, head/window id, object base, pushbuffer memory, suspend put pointer, and optional GSP RM object.
- `struct nvkm_disp_chan_func` abstracts pushbuffer setup, init/fini, interrupt toggling, user MMIO address calculation, and RAMHT binding.
- `struct nvkm_disp_chan_user` maps an NVIF class to a function table, channel-id bases, and optional method decoder.
- `struct nvkm_disp_mthd_list` and `struct nvkm_disp_chan_mthd` describe EVO method-to-register mappings for debug dumps.

## Control Flow
The header has no runtime flow, but it defines the lifecycle expected by `chan.c`: choose a `nvkm_disp_chan_user`, create a `nvkm_disp_chan`, call optional `push`, then dispatch through `init`, `fini`, `intr`, `user`, and `bind`. Generation files fill the exported user descriptors and method tables.

## Dependencies
It includes `core/object.h` and `priv.h`, and depends on display-engine types from `engine/disp.h` through `priv.h`. It forward-declares function implementations spread across NV50, GF119, GP102, and GV100 display files.

## Integration Points
Every chip display `nvkm_disp_func.user[]` table points at one or more `nvkm_disp_chan_user` instances declared here. Method debug output is consumed by `nv50_disp_chan_mthd()` and reused across generation-specific interrupt error handlers.

## Risks
The `ctrl` and `user` ids are hardware ABI values. A wrong exported descriptor can map userspace to the wrong MMIO page or acknowledge the wrong interrupt bit. The method-list structures use sentinel entries and signed `prev` offsets, so malformed tables can produce misleading debug dumps.

## Test/Build Signals
Compile-time signals are strong because all generation files share these declarations. Runtime signals are channel creation for cursor/base/core/window classes, correct user mapping size/address, and useful method dumps on display-channel exceptions.
