# Research: sources/linux/drivers/net/ethernet/huawei/hinic/Makefile

## Purpose
`hinic/Makefile` defines the object composition for the HiNIC driver module or built-in object.

## Important APIs/data structures
The file declares `obj-$(CONFIG_HINIC) += hinic.o` and lists the component objects in `hinic-y`: main netdev logic, TX/RX, port operations, hardware device and queues, command queues, work queues, management, API command chain, event queues, hardware interface, common helpers, ethtool, devlink, mailbox, SR-IOV, and debugfs.

## Control flow
When `CONFIG_HINIC` is enabled, kbuild links the listed `hinic-y` objects into `hinic.o`. Built-in versus module linkage is decided by the tristate value of `CONFIG_HINIC`.

## Dependencies
This file depends on the listed C files existing in the same directory and on the symbol defined in `hinic/Kconfig`. Several listed objects depend on shared headers such as `hinic_dev.h`, `hinic_hw_dev.h`, and port/queue headers.

## Integration points
The object list ties the support files in this work item into the complete HiNIC driver. In particular, `hinic_common.o`, `hinic_ethtool.o`, `hinic_devlink.o`, `hinic_hw_api_cmd.o`, and `hinic_debugfs.o` are compiled as part of the same final object.

## Risks
Missing a required object can cause unresolved symbols or disabled runtime behavior. Adding a new source file without updating this list means it will not be linked. Object ordering is usually not semantically important for C linkage, but all module init/exit and exported symbols must resolve within the final link.

## Test/build signals
With `CONFIG_HINIC=m`, kbuild should compile each listed object and link `hinic.ko`. With `CONFIG_HINIC=y`, the same objects should link into the kernel image without unresolved symbols.
