# Research: sources/linux/drivers/nvmem/layouts/u-boot-env.h

## Purpose
Defines the small shared format contract used by the U-Boot environment layout parser and MTD-backed provider.

## Important APIs/data structures
`enum u_boot_env_format` names the supported wire formats: single image, redundant image, and Broadcom image. The header declares `u_boot_env_parse(struct device *, struct nvmem_device *, enum u_boot_env_format)`.

## Control flow
The header has no runtime flow; consumers include it, select a format from OF match data, and call the parser after an NVMEM provider has been registered.

## Dependencies
Relies on forward declarations from included Linux types at use sites: `struct device`, `struct nvmem_device`, and the NVMEM provider interfaces.

## Integration points
Bridges `layouts/u-boot-env.c` with `drivers/nvmem/u-boot-env.c`, keeping format IDs consistent between layout registration and MTD-backed parsing.

## Risks
Adding a format here requires updating all switch users in the parser; the current parser switch has no default branch, so enum drift would be dangerous if not handled together.

## Test/build signals
Build failures around this header show up as missing enum values or an unresolved `u_boot_env_parse()` symbol when either side is disabled or mismatched.
