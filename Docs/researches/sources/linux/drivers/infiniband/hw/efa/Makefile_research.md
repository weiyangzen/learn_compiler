# Research: sources/linux/drivers/infiniband/hw/efa/Makefile

## Purpose
`Makefile` defines the object composition for the Amazon EFA RDMA driver.

## Important APIs/Data Structures
- `obj-$(CONFIG_INFINIBAND_EFA) += efa.o` connects the Kconfig symbol to the aggregate driver object.
- `efa-y := efa_com_cmd.o efa_com.o efa_main.o efa_verbs.o` lists component objects linked into `efa.o`.

## Control Flow
There is no runtime control flow. Kbuild includes `efa.o` only when `CONFIG_INFINIBAND_EFA` is enabled, and links the communication, command, main, and verbs objects into that module or built-in object.

## Dependencies
The file depends on the Kbuild system and the `CONFIG_INFINIBAND_EFA` symbol from the adjacent Kconfig. It assumes the listed C files exist in the same directory.

## Integration Points
This is the build integration point for `efa_com.c`, `efa_com_cmd.c`, `efa_main.c`, and `efa_verbs.c`. The reports in this work item cover `efa_com.c` plus headers used by all of these objects.

## Risks
Adding a source file without updating `efa-y`, or renaming one of the listed objects, would break build coverage. Optional feature code in headers must be reachable from one of these objects or it will not be compiled into the driver.

## Test/Build Signals
`make` with `CONFIG_INFINIBAND_EFA=y` or `m` should compile the four listed objects and link `efa.o`. A build failure for a missing object path is the main signal for this file.
