# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fault/user.c

## Purpose
Exposes a selected Nouveau fault buffer as an `nvkm_object` that userspace can map and subscribe to for pending-fault events.

## Important APIs/Data Structures
Data/function tables and macros:
- `nvkm_object_func nvkm_ufault`
Important functions:
- `nvkm_ufault_uevent`
- `nvkm_ufault_map`
- `nvkm_ufault_fini`
- `nvkm_ufault_init`
- `nvkm_ufault_dtor`
- `nvkm_ufault_new`
Function-table hooks set in this file:
- `dtor`
- `init`
- `map`
- `uevent`

## Control Flow
`nvkm_ufault_new()` unpacks `nvif_clb069_v0`, selects `fault->buffer[user.rp]`, returns entries/get/put register metadata, and installs object methods. Object init/fini call the chipset buffer init/fini hooks; map returns BAR2 instance-space IO mapping for the pinned buffer; uevent registers for pending-buffer events.

## Dependencies
Local includes and kernel/Nouveau headers used here: `priv.h`, `core/memory.h`, `core/event.h`, `subdev/mmu.h`, `nvif/clb069.h`, `nvif/unpack.h`

## Integration Points
This file bridges the internal `nvkm_fault_buffer` object to NVIF class `VOLTA_FAULT_BUFFER_A`, core event delivery, BAR2 resource mapping, and MMU-backed buffer memory.

## Risks
The object destructor deliberately does not free the shared buffer, so lifetime depends on the parent fault subdevice. Bad argument-size handling or wrong `user.rp` selection would expose invalid metadata or the wrong fault stream.

## Test/Build Signals
Build coverage comes from compiling the Nouveau `nvkm` objects that include this file through `fb/Kbuild` or the fault subdevice build. Runtime validation is hardware-dependent: successful probe, correct VRAM/fault-buffer sizing, clean subdevice init/fini, absence of Nouveau `nvkm_error()` diagnostics, and working modeset/VM-fault paths are the practical signals for this code.
