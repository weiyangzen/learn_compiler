# Research: sources/linux/drivers/cdx/controller/Makefile

## Purpose
This Makefile defines the controller-side aggregate object for the CDX transport implementation. It ties the `CONFIG_CDX_CONTROLLER` symbol to the composite controller module/object.

## Important APIs/data structures
- `obj-$(CONFIG_CDX_CONTROLLER) += cdx-controller.o`

## Control flow
- When `CONFIG_CDX_CONTROLLER` is enabled, Kbuild produces `cdx-controller.o`.
- The per-object source list is resolved by standard Kbuild naming conventions against the controller directory contents.

## Dependencies
- Depends on `drivers/cdx/controller/Kconfig` defining `CONFIG_CDX_CONTROLLER`.
- Also depends on the parent `drivers/cdx/Makefile` descending into this directory when `CONFIG_CDX_BUS` is set.

## Integration points
- Serves as the build aggregation point for `cdx_controller.c`, `cdx_rpmsg.c`, `mcdi.c`, `mcdi_functions.c`, and associated headers/protocol definitions.

## Risks
- The file is intentionally minimal, so source aggregation is implicit; maintainers need to know Kbuild’s multi-object module conventions to infer which `.c` files become part of `cdx-controller.o`.

## Test/build signals
- Build success for `cdx-controller.o` is the primary signal.
- Any missing source/object linkage in the subtree surfaces through unresolved references at this aggregation layer.
