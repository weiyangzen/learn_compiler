# Research: sources/linux/drivers/infiniband/hw/usnic/Makefile

## Purpose
This Makefile defines the usNIC verbs module build. It sets the include path needed for Cisco enic headers and lists the object files linked into `usnic_verbs.o`.

## Important APIs/Data Structures
The key build variables are `ccflags-y`, `obj-$(CONFIG_INFINIBAND_USNIC)`, and `usnic_verbs-y`. The object list includes forwarding, transport, UIOM, interval tree, VNIC resource management, IB main/device registration, QP group handling, sysfs, verbs, and debugfs components.

## Control Flow
The kernel build system includes this file when traversing the InfiniBand hardware drivers. If `CONFIG_INFINIBAND_USNIC` is enabled, the listed objects are compiled and linked in the order declared by `usnic_verbs-y`.

## Dependencies
It depends on `drivers/net/ethernet/cisco/enic` headers via `ccflags-y`. It also assumes all listed source files are present, including `usnic_uiom_interval_tree.c` and `usnic_vnic.c`, even though those are outside this work item.

## Integration Points
This file ties the source-level modules into one loadable/built-in driver named from `DRV_NAME` in the code. It is the build integration point between the Kconfig symbol and the C implementation files.

## Risks
Missing enic headers, missing object files, or stale object ordering can break builds. Since `usnic_vnic.o` and the interval tree are required but not part of this report set, changes to those files can still affect build success.

## Test/Build Signals
A successful `CONFIG_INFINIBAND_USNIC=m` build should compile all listed objects and link `usnic_verbs.o` without unresolved references to enic, vnic, UIOM interval, or RDMA core symbols.
