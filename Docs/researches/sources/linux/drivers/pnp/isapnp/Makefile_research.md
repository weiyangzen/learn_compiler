# Research: sources/linux/drivers/pnp/isapnp/Makefile

## Purpose
This Makefile builds the ISA Plug and Play protocol object.

## Important APIs/data structures
- `obj-y += pnp.o` creates a composite ISA PnP object.
- `pnp-y := core.o compat.o` includes the protocol implementation and legacy compatibility API.
- `pnp-$(CONFIG_PROC_FS) += proc.o` adds procfs register-dump support when procfs is enabled.

## Control flow
The build always includes core and compatibility support for ISA PnP when the directory is selected, with optional procfs support.

## Dependencies
Selection comes from `CONFIG_ISAPNP`; optional procfs code depends on `CONFIG_PROC_FS`.

## Integration points
The composite object registers the `isapnp_protocol`, exports compatibility helpers, and optionally exposes `/proc/bus/isapnp` entries.

## Risks
The procfs object provides direct configuration register reads; it must not be built without procfs support. Object naming must stay aligned with the top-level PNP Makefile's subdirectory inclusion.

## Test/build signals
ISA PnP builds should produce `drivers/pnp/isapnp/pnp.o`; procfs-enabled builds should also compile `proc.o`.
