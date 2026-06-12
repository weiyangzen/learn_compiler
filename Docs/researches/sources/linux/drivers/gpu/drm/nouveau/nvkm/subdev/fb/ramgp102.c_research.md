# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgp102.c

## Purpose
Provides the GP102 RAM constructor entry point that delegates to GP100 RAM logic with GP102-family behavior.

## Important APIs/Data Structures
Data/function tables and macros:
- `nvkm_ram_func gp102_ram`
Important functions:
- `gp102_ram_new`
Function-table hooks set in this file:
- `init`

## Control Flow
`gp102_ram_new()` is a narrow constructor wrapper; it creates RAM state through the shared Pascal path declared in `ram.h`.

## Dependencies
Local includes and kernel/Nouveau headers used here: `ram.h`, `subdev/bios.h`

## Integration Points
Referenced by GP102, GV100, TU102/GA102-derived FB tables where Pascal-style RAM setup is reused or minimal under firmware control.

## Risks
Because the file is intentionally small, most risk is inherited from the shared Pascal RAM implementation and from pairing it with the correct FB function table.

## Test/Build Signals
Build coverage comes from compiling the Nouveau `nvkm` objects that include this file through `fb/Kbuild` or the fault subdevice build. Runtime validation is hardware-dependent: successful probe, correct VRAM/fault-buffer sizing, clean subdevice init/fini, absence of Nouveau `nvkm_error()` diagnostics, and working modeset/VM-fault paths are the practical signals for this code.
