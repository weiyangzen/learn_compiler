# Research: sources/linux/arch/arc/plat-sim/platform.c

## Purpose
This file defines the ARC simulation machine description and maps a small set of DT compatible strings to the generic simulation platform identity.

## Important APIs/data structures
- `simulation_compat[]` is the compatible-string table, with entries varying by `CONFIG_ISA_ARCOMPACT`.
- `MACHINE_START(SIMULATION, "simulation")` registers the machine and points `.dt_compat` at that table.

## Control flow
- Early device-tree matching chooses this machine description when one of the listed simulation compatibles is present.
- There are no extra callbacks beyond machine identification, so execution simply hands control to generic ARC platform/DT initialization after the match.

## Dependencies
- Uses `<asm/mach_desc.h>` machine-description macros.
- Relies on boot DT compatible strings such as `snps,nsim`, `snps,nsimosci`, `snps,nsimosci_hs`, or `snps,zebu_hs`.

## Integration points
- This is a pure registration point: it connects DT compatibles to ARC machine-selection logic.

## Risks
- Compatible-string drift between DTS files and this table would prevent the simulation machine from being selected.
- There is no platform-specific recovery path because the file only supplies identity, not fallback logic.

## Test/build signals
- Successful integration is visible when a simulation DT boots and the ARC machine selection resolves to this descriptor.
