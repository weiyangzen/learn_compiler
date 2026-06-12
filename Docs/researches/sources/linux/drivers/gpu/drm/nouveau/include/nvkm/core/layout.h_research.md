# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/core/layout.h

## Purpose
Lists the per-device NVKM subsystem and engine layout entries that are expanded by `NVKM_LAYOUT_ONCE`/`NVKM_LAYOUT_INST` in device declarations.

## Important APIs/Data Structures
- Structs: `nvkm_fsp`, `nvkm_gsp`, `nvkm_top`, `nvkm_vfn`, `nvkm_pci`, `nvkm_bios`, `nvkm_devinit`, `nvkm_subdev`, `nvkm_gpio`, `nvkm_i2c`, `nvkm_fuse`, `nvkm_mc` and 23 more.

## Control Flow
The file is intentionally macro-expanded by includers. A device header defines `NVKM_LAYOUT_ONCE` and `NVKM_LAYOUT_INST`, includes this file, and receives either struct members or constructor table entries for each listed subsystem/engine.

## Dependencies
- No direct includes; dependencies are supplied by the translation units that include this ABI header.

## Integration Points
- Integrated with NVKM internal object, subdevice, engine, interrupt, firmware, and memory layers.
- Declarations present: structs `nvkm_fsp`, `nvkm_gsp`, `nvkm_top`, `nvkm_vfn`, `nvkm_pci`, `nvkm_bios`, `nvkm_devinit`, `nvkm_subdev`, `nvkm_gpio`, `nvkm_i2c` and 25 more; functions none declared.

## Risks
Because the file is included multiple times with different macro definitions, adding or reordering entries changes generated members and constructor tables across the device core. Macro arguments must remain compatible with every includer.

## Test/Build Signals
- Build signal: intended to be included through controlled macro expansion rather than a conventional include guard.
- validated through Nouveau build coverage and subsystem-specific initialization, interrupt, firmware, or object lifecycle tests/execution.
