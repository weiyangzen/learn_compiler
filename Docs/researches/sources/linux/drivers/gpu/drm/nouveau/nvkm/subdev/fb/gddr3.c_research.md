# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gddr3.c

## Purpose
Calculates GDDR3 mode-register values from BIOS timing and RAM configuration data.

## Important APIs/Data Structures
Important functions:
- `ramxlat`
- `nvkm_gddr3_calc`

## Control Flow
`nvkm_gddr3_calc()` selects timing-version fields, derives CL/CWL/WR/DLL/ODT/RON, translates CAS/write-recovery values through local lookup tables, validates ranges, and updates MR0/MR1 bitfields.

## Dependencies
Local includes and kernel/Nouveau headers used here: `ram.h`

## Integration Points
Used by RAM reclocking implementations through the declaration in `ram.h`; it consumes `ram->next->bios` timing data and updates `ram->mr[]` for later programming by generation-specific RAM code.

## Risks
The translation tables contain vendor/documentation caveats, and unsupported timing versions return `-ENOSYS`. A bad BIOS timing interpretation produces invalid mode registers rather than a simple compile failure.

## Test/Build Signals
Build coverage comes from compiling the Nouveau `nvkm` objects that include this file through `fb/Kbuild` or the fault subdevice build. Runtime validation is hardware-dependent: successful probe, correct VRAM/fault-buffer sizing, clean subdevice init/fini, absence of Nouveau `nvkm_error()` diagnostics, and working modeset/VM-fault paths are the practical signals for this code.
