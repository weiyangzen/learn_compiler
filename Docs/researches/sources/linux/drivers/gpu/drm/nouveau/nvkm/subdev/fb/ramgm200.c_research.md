# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgm200.c

## Purpose
Specializes GM200 RAM support with a GM200-specific FBP amount probe while reusing GM107/GK104 RAM infrastructure.

## Important APIs/Data Structures
Data/function tables and macros:
- `nvkm_ram_func gm200_ram`
Important functions:
- `gm200_ram_probe_fbp_amount`
- `gm200_ram_new`
Function-table hooks set in this file:
- `calc`
- `dtor`
- `init`
- `probe_fbp`
- `probe_fbp_amount`
- `probe_fbpa_amount`
- `prog`
- `tidy`

## Control Flow
`gm200_ram_new()` supplies a function table with the amount-probe override to `gk104_ram_new_()`.

## Dependencies
Local includes and kernel/Nouveau headers used here: `ram.h`

## Integration Points
Used by GM200 FB constructors that otherwise share Maxwell/GK104 RAM calculation and programming machinery.

## Risks
Incorrect amount probing can expose unavailable VRAM or hide usable memory. The rest of the path inherits the GK104 reclocking risks.

## Test/Build Signals
Build coverage comes from compiling the Nouveau `nvkm` objects that include this file through `fb/Kbuild` or the fault subdevice build. Runtime validation is hardware-dependent: successful probe, correct VRAM/fault-buffer sizing, clean subdevice init/fini, absence of Nouveau `nvkm_error()` diagnostics, and working modeset/VM-fault paths are the practical signals for this code.
