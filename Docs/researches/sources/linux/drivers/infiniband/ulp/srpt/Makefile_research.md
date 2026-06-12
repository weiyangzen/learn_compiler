# Research: sources/linux/drivers/infiniband/ulp/srpt/Makefile

## Purpose
This Makefile connects the SRPT Kconfig option to the build artifact for the SRP target driver.

## Important APIs/Data Structures
The only build rule is `obj-$(CONFIG_INFINIBAND_SRPT) += ib_srpt.o`, which builds `ib_srpt.c` into either a built-in object or a module depending on the Kconfig setting.

## Control Flow
Kbuild expands `obj-y` or `obj-m` from `CONFIG_INFINIBAND_SRPT` and compiles `ib_srpt.o` when the option is enabled.

## Dependencies
This file depends on the `INFINIBAND_SRPT` symbol declared in the adjacent Kconfig file. The resulting object depends on the headers and subsystems used by `ib_srpt.c` and `ib_srpt.h`.

## Integration Points
It is the build-system integration point for the SRPT ULP directory. It does not list multiple objects, so all implementation is compiled from `ib_srpt.c`.

## Risks
The file is minimal. The main risk is build omission if `CONFIG_INFINIBAND_SRPT` is renamed or if future SRPT sources are added without updating this rule.

## Test/Build Signals
With `CONFIG_INFINIBAND_SRPT=y`, `ib_srpt.o` should appear in the built-in object graph. With `CONFIG_INFINIBAND_SRPT=m`, the kernel build should produce `ib_srpt.ko`.
