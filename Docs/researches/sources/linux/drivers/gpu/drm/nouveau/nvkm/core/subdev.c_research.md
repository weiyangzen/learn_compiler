# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/core/subdev.c

## Purpose
Provides common NVKM subdevice lifecycle, reference-counted power management, interrupt/info delegation, construction, deletion, and disable support.

## Important APIs/data structures
Exports subdevice init/oneinit/preinit/fini/ref/unref/del/disable/constructor helpers and `nvkm_subdev_type[]`. Uses `struct nvkm_subdev`, `struct nvkm_subdev_func`, refcount/mutex use tracking, device subdevice list, and MC reset.

## Control flow
Reference acquisition initializes a disabled subdevice on first user; unref powers it off when the refcount drops to zero. Init runs one-time init once, sets enabled, and calls backend init. Fini calls backend fini, clears enabled, and resets through MC. Constructor names the subdevice from layout metadata, sets debug level, and links into the device list.

## Dependencies
Depends on device layout/type definitions, MC reset, option debug parsing, and backend subdevice callbacks.

## Integration points
Base for engines and hardware subdevices throughout NVKM.

## Risks
Refcount/mutex ordering controls hardware lifetime. Fini ignores errors for poweroff but returns errors for suspend states. Disable mutates the owning device pointer and deletes the subdevice from the list.

## Test/build signals
Test first-ref init, last-unref fini, oneinit idempotence, suspend/runtime suspend error handling, interrupt delegation, and subdevice disable.
