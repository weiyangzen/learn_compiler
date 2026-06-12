# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ram.h

## Purpose
Declares the private RAM helper API, generation-specific RAM constructors, and memory-type-specific mode-register calculation helpers.

## Important APIs/Data Structures
Data/function tables and macros:
- `__NVKM_FB_RAM_PRIV_H__`

## Control Flow
This header has no executable flow; it establishes the call graph where FB oneinit calls a chipset `*_ram_new()`, generic RAM helpers construct `struct nvkm_ram`, and reclocking paths optionally call calc/prog/tidy/init methods through `struct nvkm_ram_func`.

## Dependencies
Local includes and kernel/Nouveau headers used here: `priv.h`

## Integration Points
It connects legacy NV04/NV40/NV50 families, GT215/MCP77, Fermi/Kepler/Maxwell/Pascal constructors, and SDR/GDDR mode-register calculators to the common framebuffer code.

## Risks
Constructor prototypes encode hardware family boundaries. Mixing a RAM constructor with the wrong FB hook table can yield incorrect VRAM sizing, partition counts, timing tables, or mode-register programming.

## Test/Build Signals
Build coverage comes from compiling the Nouveau `nvkm` objects that include this file through `fb/Kbuild` or the fault subdevice build. Runtime validation is hardware-dependent: successful probe, correct VRAM/fault-buffer sizing, clean subdevice init/fini, absence of Nouveau `nvkm_error()` diagnostics, and working modeset/VM-fault paths are the practical signals for this code.
