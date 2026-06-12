# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mc/Kbuild

## Purpose
Declares the Nouveau MC subdevice object list for the kernel build.

## Important APIs/Data Structures
The file appends `base.o` and generation-specific MC objects from NV04 through GA100 to `nvkm-y`.

## Control Flow
Kbuild aggregates each listed object into the Nouveau `nvkm` build. The object files then provide constructors and function tables selected by chipset code.

## Dependencies
Depends on source/object names matching the MC implementation files. It does not include C headers directly.

## Integration Points
Integrates all MC implementations into the compiled driver; omitting an entry removes support or breaks references for that generation.

## Risks
Object list drift is the primary risk when adding, removing, or renaming MC implementations.

## Test/Build Signals
Build signal is successful compilation/linking of every listed `nvkm/subdev/mc/*.o`; there is no direct runtime behavior in this file.
