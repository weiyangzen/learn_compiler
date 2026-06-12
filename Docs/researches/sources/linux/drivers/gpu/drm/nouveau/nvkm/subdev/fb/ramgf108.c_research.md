# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgf108.c

## Purpose
Specializes GF100 RAM probing for GF108 by overriding the FBP amount calculation and reusing the GF100 RAM constructor flow.

## Important APIs/Data Structures
Data/function tables and macros:
- `nvkm_ram_func gf108_ram`
Important functions:
- `gf108_ram_probe_fbp_amount`
- `gf108_ram_new`
Function-table hooks set in this file:
- `calc`
- `init`
- `probe_fbp`
- `probe_fbp_amount`
- `probe_fbpa_amount`
- `prog`
- `tidy`

## Control Flow
`gf108_ram_new()` passes a small `nvkm_ram_func` table into `gf100_ram_new_()`, so the common GF100 constructor/prog/calc path remains active while amount probing differs.

## Dependencies
Local includes and kernel/Nouveau headers used here: `ram.h`

## Integration Points
Connects GF108 FB function tables to the shared Fermi RAM infrastructure declared in `ram.h`.

## Risks
The value of this file is the hardware-specific probe override; using the base GF100 amount logic on GF108 could mis-size VRAM partitions.

## Test/Build Signals
Build coverage comes from compiling the Nouveau `nvkm` objects that include this file through `fb/Kbuild` or the fault subdevice build. Runtime validation is hardware-dependent: successful probe, correct VRAM/fault-buffer sizing, clean subdevice init/fini, absence of Nouveau `nvkm_error()` diagnostics, and working modeset/VM-fault paths are the practical signals for this code.
