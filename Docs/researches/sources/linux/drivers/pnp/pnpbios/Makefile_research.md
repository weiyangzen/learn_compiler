# Research: sources/linux/drivers/pnp/pnpbios/Makefile

## Purpose
This Makefile builds the legacy PNPBIOS backend composite object.

## Important APIs/data structures
- `obj-y := pnp.o` creates the composite object.
- `pnp-y := core.o bioscalls.o rsparser.o` includes enumeration, BIOS-call, and resource parser logic.
- `pnp-$(CONFIG_PNPBIOS_PROC_FS) += proc.o` adds the procfs interface when configured.

## Control flow
When selected by the top-level PNP build, the backend always includes core BIOS support and optionally includes procfs access.

## Dependencies
Selection depends on `CONFIG_PNPBIOS`; proc support depends on `CONFIG_PNPBIOS_PROC_FS`.

## Integration points
The composite object registers the PNPBIOS protocol, makes low-level BIOS calls, parses BIOS node resource streams, and optionally exposes `/proc/bus/pnp`.

## Risks
All three core objects are tightly coupled through `pnpbios.h`; missing one breaks enumeration or resource configuration. Optional procfs support should remain gated because it exposes direct BIOS writes.

## Test/build signals
PNPBIOS builds should produce `drivers/pnp/pnpbios/pnp.o` from `core.o`, `bioscalls.o`, and `rsparser.o`; procfs builds should also compile `proc.o`.
