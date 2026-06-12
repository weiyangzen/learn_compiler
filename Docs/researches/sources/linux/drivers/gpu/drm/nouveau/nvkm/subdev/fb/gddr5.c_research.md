# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gddr5.c

## Purpose
Calculates GDDR5 mode-register values for Nouveau RAM reclocking, including a special `nuts` path for alternate broadcast behavior.

## Important APIs/Data Structures
Data/function tables and macros:
- `NOTE00`
Important functions:
- `nvkm_gddr5_calc`

## Control Flow
`nvkm_gddr5_calc()` validates supported ramcfg/timing table versions, extracts WL/CL/WR and drive/termination fields, normalizes CL/WR encodings, then updates MR0/MR1/MR3/MR5/MR6/MR7/MR8 and `mr1_nuts`.

## Dependencies
Local includes and kernel/Nouveau headers used here: `ram.h`

## Integration Points
Generation-specific RAM code such as GK104 calls this helper while preparing `ram->next` before PMU-scripted programming.

## Risks
Comments flag uncertainty around binary-driver behavior and conditional BIOS branches. Incorrect mode-register fields can break memory training or reclocking on specific GDDR5 boards.

## Test/Build Signals
Build coverage comes from compiling the Nouveau `nvkm` objects that include this file through `fb/Kbuild` or the fault subdevice build. Runtime validation is hardware-dependent: successful probe, correct VRAM/fault-buffer sizing, clean subdevice init/fini, absence of Nouveau `nvkm_error()` diagnostics, and working modeset/VM-fault paths are the practical signals for this code.
