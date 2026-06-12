# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/device/user.c

## Purpose
This file implements the user-visible NVKM device object. It exposes device info/time methods, maps BAR0 PRI, manages refcounted device init/fini, and enumerates child classes.

## Important APIs/Data Structures
- `struct nvkm_udevice` embeds an NVKM object and stores the selected device pointer.
- `nvkm_udevice_info()` supports version 0 summary info and version 1 per-unit queries.
- `nvkm_udevice_time()` returns timer ticks from the timer subdev.
- `nvkm_udevice_init()`/`fini()` maintain `device->refcount` under `device->mutex`.
- `nvkm_udevice_child_get()` enumerates DMAOBJ, FIFO, DISP child classes, then control/MMU/fault/VFN user classes.
- `nvkm_udevice_sclass` exposes `NV_DEVICE`.

## Control Flow
Object creation finds the requested device by client handle. Init increments the refcount and calls `nvkm_device_init()` only for the first user; fini decrements and calls `nvkm_device_fini()` when the last user closes. Method dispatch handles info and time requests. Mapping returns the BAR0 PRI resource from the transport callback. Child enumeration walks selected engines and then standalone user/control classes.

## Dependencies
The file depends on `priv.h`, `ctrl.h`, client/object infrastructure, FB, instmem, timer subdevs, and NVIF device class/method structures.

## Integration Points
Clients instantiate `NV_DEVICE` through `nvkm_udevice_sclass`. The object gates the core device lifecycle and is the parent for control, MMU, fault, VFN, display, FIFO, and DMA object user APIs.

## Risks
Refcount correctness is critical: failed init restores the count, and failed suspend fini restores it for active users. Info reporting depends on optional subdevs being present. Child enumeration currently limits engine classes to a fixed DMAOBJ/FIFO/DISP mask before extra user classes.

## Test/Build Signals
Build validates NVIF ABI structures and child class symbols. Runtime tests should query device info/time, map BAR0, open multiple device objects to verify single init/fini behavior, and enumerate expected child classes on different chipsets.
