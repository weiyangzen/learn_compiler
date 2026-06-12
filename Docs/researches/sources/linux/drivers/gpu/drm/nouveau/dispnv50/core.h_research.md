# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/core.h

## Purpose
This header declares the NV50 display core channel object, its generation-specific function table, output function interfaces, and constructors for all supported core display classes.

## Important APIs/Data Structures
- `struct nv50_core` stores the function table, display pointer, DMA channel, and whether windows need ownership assignment.
- `struct nv50_core_func` groups callbacks for init, notifier setup/wait, capability init, update, window ownership, heads, CRC, and DAC/PIOR/SOR output control.
- `struct nv50_outp_func` defines output resource control and capability hooks.
- Constructor declarations cover 507d, 827d, 907d, 917d, c37d, c57d, and ca7d generations.

## Control Flow
The header has no runtime flow, but it defines how the core dispatcher and commit paths call into generation-specific implementations. Core creation selects one function table; later display code calls through that table for update, caps, head programming, output control, and CRC.

## Dependencies
It includes `disp.h`, `atom.h`, `crc.h`, and nouveau encoder declarations. Conditional CRC members are only present when debugfs is enabled.

## Integration Points
`core.c` uses the constructor declarations. Versioned core files populate function tables. DAC, SOR, PIOR, head, and CRC modules plug into `struct nv50_core_func` through pointers declared here.

## Risks
Function table compatibility is critical: a missing callback for a selected generation can break modesets or debugfs CRC. Conditional CRC fields must match Kbuild's debugfs object selection.

## Test/Build Signals
Compile success validates cross-file declarations. Runtime signals include successful core init, capability setup, display update notifications, and output control through the selected function table.
