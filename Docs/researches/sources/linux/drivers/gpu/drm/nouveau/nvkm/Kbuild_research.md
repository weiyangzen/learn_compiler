# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/Kbuild

## Purpose
Top-level NVKM Kbuild fragment that includes all major Nouveau kernel-mode subsystem build fragments.

## Important APIs/data structures
The file has no C APIs; it includes `nvkm/core/Kbuild`, `nvkm/nvfw/Kbuild`, `nvkm/falcon/Kbuild`, `nvkm/subdev/Kbuild`, and `nvkm/engine/Kbuild`.

## Control flow
The parent Nouveau build includes this file, then each nested Kbuild appends objects to `nvkm-y` for the final driver link.

## Dependencies
Depends on the included Kbuild fragments existing at the expected `$(src)/nvkm/...` paths.

## Integration points
Build integration root for NVKM core, firmware, Falcon, subdevice, and engine implementations.

## Risks
Missing or stale include paths silently remove entire subsystem families from the build or fail at Kbuild parse time.

## Test/build signals
Full Nouveau or kernel builds verify that all included fragments parse and contribute object files.
