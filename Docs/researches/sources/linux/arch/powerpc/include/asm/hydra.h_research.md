# Research: sources/linux/arch/powerpc/include/asm/hydra.h

## Purpose
Defines the register map and interrupt numbering for the Hydra Mac I/O controller. It serves as the MMIO layout contract for classic Power Macintosh hardware blocks behind Hydra.

## Important APIs/Data Structures
- `struct Hydra` lays out the entire mapped controller space, including DMA channels, SCSI, ADB, SCC, VIA, and OpenPIC windows.
- The global `Hydra` pointer exposes the mapped controller base.
- `HYDRA_FC_*` bits describe the feature-control register.
- `HYDRA_INT_*` constants enumerate OpenPIC interrupt sources originating from Hydra blocks.

## Control Flow
- There is no executable logic in this header.
- Platform code maps the Hydra MMIO block, uses the `Hydra` structure to locate subdevices, and manipulates feature-control bits or interrupt numbers accordingly.

## Dependencies
- Depends on PowerPC kernel types and MMIO annotations.
- Assumes platform code establishes the `Hydra` mapping.

## Integration Points
- Used by PowerMac support for SCC, SCSI, ADB, VIA, OpenPIC, and DMA-backed peripheral initialization.

## Risks
- The giant packed register layout must exactly match hardware offsets.
- A wrong interrupt source number or feature bit would misroute interrupts or disable subdevices.

## Test/Build Signals
- Build coverage is limited because the header is definition-only.
- Runtime validation depends on correct peripheral enumeration and interrupt routing on Hydra-based machines.
