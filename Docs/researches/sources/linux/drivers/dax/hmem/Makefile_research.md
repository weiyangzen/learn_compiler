# Research: sources/linux/drivers/dax/hmem/Makefile

## Purpose

This Makefile is the build manifest for the HMEM DAX subdirectory. It determines which helper file is always part of the subdirectory build and which platform-facing driver object is conditional on `CONFIG_DEV_DAX_HMEM`.

## Important APIs/Data Structures

- There are no runtime APIs here; the important declarations are `obj-y += device.o` and `obj-$(CONFIG_DEV_DAX_HMEM) += hmem.o`.
- This split means resource discovery support in `device.c` is always compiled for the subdirectory, while the driver that turns those resources into devdax devices is optional.

## Control Flow

At build time, `device.o` is always present under `drivers/dax/hmem/`, while `hmem.o` is included only when HMEM DAX support is enabled. That arrangement lets the generic soft-reserved resource registration code exist independently of whether the full HMEM devdax frontend is configured.

## Dependencies

- Kbuild conditionals and the `CONFIG_DEV_DAX_HMEM` symbol from `drivers/dax/Kconfig`.

## Integration Points

- Included from the parent `drivers/dax/Makefile` via `obj-y += hmem/`.
- Controls whether `walk_hmem_resources()` support alone is present or whether the full HMEM platform driver stack is built.

## Risks

- If this file accidentally made `hmem.o` unconditional, systems without the intended configuration would still try to register HMEM drivers.
- If `device.o` were made conditional instead, later code expecting the resource registry helpers could fail to link.

## Test/Build Signals

- Build signal: successful linkage of the `drivers/dax/hmem/` objects under different `CONFIG_DEV_DAX_HMEM` settings is the primary validation.
- Runtime signal: with HMEM enabled, both resource registration and platform-driver behavior should appear; without it, only the always-built helper layer should remain available.

