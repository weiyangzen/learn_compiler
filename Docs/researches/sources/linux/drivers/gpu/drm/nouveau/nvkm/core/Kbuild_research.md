# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/core/Kbuild

## Purpose
Lists the NVKM core infrastructure object files built into Nouveau.

## Important APIs/data structures
The `nvkm-y` variable includes client, engine, enum, event, firmware, gpuobj, interrupt, ioctl, memory, allocator, object, proxy, option, RAMHT, subdevice, and uevent objects.

## Control flow
When included by `nvkm/Kbuild`, each listed `.o` is appended to the linked NVKM object set.

## Dependencies
Depends on every listed source file compiling and on headers under `core/`, `subdev/`, and `nvif/` remaining compatible.

## Integration points
Provides the build backbone for server-side NVIF/NVKM object management and lifecycle code used by all engines/subdevices.

## Risks
Forgetting to add a new core source here causes unresolved symbols or missing functionality. Removing a file without updating callers breaks link.

## Test/build signals
Kernel build/link is the key signal. Unresolved symbols usually identify mismatches between this list and exported core functions.
