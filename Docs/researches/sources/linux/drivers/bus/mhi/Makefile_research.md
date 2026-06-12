# Research: sources/linux/drivers/bus/mhi/Makefile

## Purpose
Selects which MHI subdirectories are built based on the top-level MHI Kconfig symbols.

## Important APIs/data structures
- `obj-$(CONFIG_MHI_BUS) += host/`
- `obj-$(CONFIG_MHI_BUS_EP) += ep/`

## Control flow
- During Kbuild evaluation, enabling `CONFIG_MHI_BUS` descends into `drivers/bus/mhi/host/`.
- Enabling `CONFIG_MHI_BUS_EP` descends into `drivers/bus/mhi/ep/`.

## Dependencies
- Kbuild object-selection semantics.
- The host and endpoint subdirectory Makefiles.

## Integration points
- Serves as the build-system bridge between top-level MHI config symbols and the concrete host/endpoint implementations.

## Risks
- Very low; incorrect symbol names or directory changes would drop entire MHI subtrees from builds.

## Test/build signals
- Build signal is the presence or absence of host/endpoint objects in the generated kernel build based on config selection.
- No runtime behavior exists in this file.
