# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/rammcp77.c

## Purpose
Implements stolen-system-memory RAM setup for MCP77/MCP79 integrated chipsets, including reserved-head/tail handling and NISO poller initialization.

## Important APIs/Data Structures
Data/function tables and macros:
- `nvkm_ram_func mcp77_ram_func`
- `mcp77_ram`
Important functions:
- `mcp77_ram_init`
- `mcp77_ram_new`
Function-table hooks set in this file:
- `init`

## Control Flow
Constructor reads stolen memory base/size registers, reserves VGA and tail/poller memory, initializes the VRAM allocator over the usable middle range, and records the stolen base. Init programs NISO poller addresses near the reserved tail and enables the clients.

## Dependencies
Local includes and kernel/Nouveau headers used here: `ram.h`

## Integration Points
Used by MCP77/MCP89 FB wrappers and the common RAM allocator. It integrates chipset registers with `nvkm_mm` over stolen memory instead of discrete VRAM.

## Risks
Reserved ranges are hard-coded for VGA/VBIOS/poller use. Incorrect base/size handling can let allocations overlap firmware or poller memory.

## Test/Build Signals
Build coverage comes from compiling the Nouveau `nvkm` objects that include this file through `fb/Kbuild` or the fault subdevice build. Runtime validation is hardware-dependent: successful probe, correct VRAM/fault-buffer sizing, clean subdevice init/fini, absence of Nouveau `nvkm_error()` diagnostics, and working modeset/VM-fault paths are the practical signals for this code.
