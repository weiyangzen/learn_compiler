# Research: sources/linux/drivers/tee/Makefile

## Purpose
This Makefile builds the common TEE framework and selected provider subdirectories. It maps Kconfig symbols to common object files and provider directories.

## Important APIs/data structures
`obj-$(CONFIG_TEE) += tee.o` builds the common framework aggregate. `tee-objs` includes `tee_core.o`, `tee_heap.o`, `tee_shm.o`, and `tee_shm_pool.o`. Provider directories are selected by `CONFIG_OPTEE`, `CONFIG_AMDTEE`, `CONFIG_ARM_TSTEE`, and `CONFIG_QCOMTEE`.

## Control flow
Kbuild evaluates configuration symbols and links the common `tee.o` from its component objects when `CONFIG_TEE` is enabled. Provider directories are recursed into only when their symbols are enabled.

## Dependencies
The object list depends on local common TEE source files and provider subdirectories. It is controlled by symbols defined in `drivers/tee/Kconfig` and sourced provider Kconfig files.

## Integration points
This file connects the generic TEE core to provider implementations such as AMDTEE. For AMDTEE specifically, enabling `CONFIG_AMDTEE` both includes `amdtee/` here and lets `drivers/tee/amdtee/Makefile` build its aggregate object.

## Risks
Common TEE code and provider code are selected independently: a provider symbol without matching common framework expectations would cause link or runtime issues, though provider Kconfig is nested under `TEE`. Missing a common object from `tee-objs` would break exported core behavior across all providers.

## Test/build signals
Build output should show `tee.o` composed from four common objects when `CONFIG_TEE` is set. Enabling provider symbols should descend into their directories without unresolved common TEE symbols.
