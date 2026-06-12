# Research: sources/linux/drivers/tee/amdtee/Makefile

## Purpose
This Makefile builds the AMDTEE provider aggregate object for the generic TEE subsystem.

## Important APIs/data structures
The build rule `obj-$(CONFIG_AMDTEE) += amdtee.o` selects the provider. `amdtee-objs` combines `core.o`, `call.o`, and `shm_pool.o`.

## Control flow
Kbuild includes this directory when selected by the top-level TEE Makefile. If `CONFIG_AMDTEE` is enabled, it compiles the three component objects and links them into `amdtee.o`.

## Dependencies
The file depends on `CONFIG_AMDTEE` from `amdtee/Kconfig` and on the local source files `core.c`, `call.c`, and `shm_pool.c`. It also relies on the generic TEE core being built by the parent Makefile.

## Integration points
The aggregate object is the provider module/built-in unit that implements AMDTEE behavior. `amdtee_if.h` defines shared host/TEE command structures used by the AMDTEE implementation sources, although it is not referenced directly by the Makefile.

## Risks
Any missing component from `amdtee-objs` can cause incomplete provider behavior or unresolved symbols. There are no optional object splits here, so all three implementation areas are always included when AMDTEE is enabled.

## Test/build signals
A configured AMDTEE build should produce `core.o`, `call.o`, `shm_pool.o`, and linked `amdtee.o`. Link errors would indicate a mismatch between this object list and the implementation's symbol dependencies.
