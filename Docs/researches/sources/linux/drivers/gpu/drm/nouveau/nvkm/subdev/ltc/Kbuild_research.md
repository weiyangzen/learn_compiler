# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/ltc/Kbuild

## Purpose
Declares the link order for the Nouveau LTC subdevice objects. It ensures the base LTC implementation and all listed generation-specific implementations are built into `nvkm`.

## Important APIs/Data Structures
The important data is the ordered list of `nvkm-y += nvkm/subdev/ltc/*.o` entries: `base.o`, `gf100.o`, `gk104.o`, `gm107.o`, `gm200.o`, `gp100.o`, `gp102.o`, `gp10b.o`, and `ga102.o`.

## Control Flow
Kbuild appends each object to the `nvkm-y` aggregate. The C files then provide constructors and function tables selected elsewhere by device chipset code.

## Dependencies
Depends on the kernel Kbuild system and the source/object names staying aligned. It does not include headers directly but controls whether the corresponding C implementations reach the final module/object.

## Integration Points
Integrates all LTC family implementations with the Nouveau build. The base object must be present for generation files that call `nvkm_ltc_new_()` and reuse shared helpers.

## Risks
Missing or misspelled object entries would produce unresolved constructors or silently omit support for a chip family. Adding a new LTC C file without updating this list would leave it unbuilt.

## Test/Build Signals
Build signal is `nvkm/subdev/ltc/*.o` appearing in the final `nvkm-y` aggregation. There are no runtime tests in this file; validation is compile/link coverage of every listed object.
