# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/Kbuild

## Purpose
Lists all Nouveau I2C subdev objects that should be built into `nvkm`, covering the core, generation-specific controllers, pads, buses, bit-bang transfer code, AUX channels, and the ANX9805 external encoder bridge.

## Important APIs/Data Structures
The file uses `nvkm-y += ...` assignments for `base.o`, generation files from `nv04.o` through `gm200.o`, pad implementations, bus implementations, AUX implementations, and `anx9805.o`.

## Control Flow
Kbuild has no runtime flow. During the kernel build, these object entries are collected into the Nouveau nvkm object list, enabling the constructors declared in the matching headers to link.

## Dependencies
Depends on the parent Nouveau Kbuild including this fragment and on each listed C file compiling under the same configuration.

## Integration Points
This file is the build graph integration point for all I2C files in this work item. Removing an entry can make an otherwise valid constructor unavailable at link time.

## Risks
Build-list drift is the main risk: adding a source file without adding it here, or leaving a stale object here, breaks compile/link behavior. Ordering is simple but still groups core code before generation-specific helpers.

## Test/Build Signals
The signal is a successful Nouveau build with all listed I2C object files included. Missing symbols such as pad, bus, or AUX constructors would indicate Kbuild drift.
