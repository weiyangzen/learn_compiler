# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgm107.c

## Purpose
Specializes GK104 RAM support for GM107/Maxwell by overriding FBP probing and reusing the GK104 RAM constructor and reclocking logic.

## Important APIs/Data Structures
Data/function tables and macros:
- `nvkm_ram_func gm107_ram`
Important functions:
- `gm107_ram_probe_fbp`
- `gm107_ram_new`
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
`gm107_ram_new()` passes a `gm107_ram` function table to `gk104_ram_new_()`, so construction, calc, prog, tidy, and init remain GK104-derived with GM107-specific partition probing.

## Dependencies
Local includes and kernel/Nouveau headers used here: `ram.h`

## Integration Points
Used by GM107 FB code to connect Maxwell hardware topology to the shared Kepler RAM reclocking implementation.

## Risks
FBP probing is the key hardware-specific behavior; mistakes misrepresent partition count/amount and poison VRAM allocator setup.

## Test/Build Signals
Build coverage comes from compiling the Nouveau `nvkm` objects that include this file through `fb/Kbuild` or the fault subdevice build. Runtime validation is hardware-dependent: successful probe, correct VRAM/fault-buffer sizing, clean subdevice init/fini, absence of Nouveau `nvkm_error()` diagnostics, and working modeset/VM-fault paths are the practical signals for this code.
