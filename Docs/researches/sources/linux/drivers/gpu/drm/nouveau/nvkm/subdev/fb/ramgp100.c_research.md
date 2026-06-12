# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgp100.c

## Purpose
Implements GP100/Pascal RAM initialization and FBPA probing, with BIOS init-script execution for memory setup.

## Important APIs/Data Structures
Data/function tables and macros:
- `nvkm_ram_func gp100_ram`
Important functions:
- `gp100_ram_init`
- `gp100_ram_probe_fbpa`
- `gp100_ram_new`
Function-table hooks set in this file:
- `init`
- `probe_fbp`
- `probe_fbp_amount`
- `probe_fbpa_amount`

## Control Flow
`gp100_ram_new()` constructs RAM state using GP100 probe helpers; `gp100_ram_init()` runs BIOS initialization paths before normal operation. `gp100_ram_probe_fbpa()` derives per-FBPA memory information for total size/partition setup.

## Dependencies
Local includes and kernel/Nouveau headers used here: `ram.h`, `subdev/bios.h`, `subdev/bios/init.h`, `subdev/bios/rammap.h`

## Integration Points
Used by GP100 FB function tables and depends on BIOS rammap/init helpers plus the common RAM constructor API.

## Risks
FBPA probing and BIOS init-script sequencing are hardware-specific. Wrong assumptions can size HBM/VRAM incorrectly or skip required memory-controller initialization.

## Test/Build Signals
Build coverage comes from compiling the Nouveau `nvkm` objects that include this file through `fb/Kbuild` or the fault subdevice build. Runtime validation is hardware-dependent: successful probe, correct VRAM/fault-buffer sizing, clean subdevice init/fini, absence of Nouveau `nvkm_error()` diagnostics, and working modeset/VM-fault paths are the practical signals for this code.
