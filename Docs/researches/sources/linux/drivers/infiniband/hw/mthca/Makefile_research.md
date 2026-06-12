# Research: sources/linux/drivers/infiniband/hw/mthca/Makefile

## Purpose
This Makefile declares the object composition for the mthca InfiniBand hardware driver.

## Important APIs/Data Structures
- `obj-$(CONFIG_INFINIBAND_MTHCA) += ib_mthca.o` binds driver output to the Kconfig symbol.
- `ib_mthca-y` lists all implementation objects linked into the driver, including command, reset, allocator, EQ/CQ/QP, MR, MAD, provider, memfree, UAR, SRQ, and catastrophic-error support.

## Control Flow
There is no runtime control flow. Kbuild uses the object list to compile and link the driver.

## Dependencies
- Depends on the `CONFIG_INFINIBAND_MTHCA` symbol from `Kconfig`.
- Each listed object must provide the internal symbols declared in `mthca_dev.h` and related headers.

## Integration Points
- Integrates the files in this work item into the same `ib_mthca` module as the provider and resource-management files not listed here.
- The object order places `mthca_main.o` and `mthca_cmd.o` first but final symbol resolution is by Kbuild link.

## Risks
- Omitting an object breaks provider callbacks, firmware commands, or resource cleanup at link time.
- Adding objects without matching Kconfig guards may pull unsupported code into all mthca builds.

## Test/Build Signals
- A successful `CONFIG_INFINIBAND_MTHCA` build links `ib_mthca.o` with every object named in `ib_mthca-y`.
- Undefined-symbol failures usually point to a missing object or a prototype mismatch in the mthca internal headers.
