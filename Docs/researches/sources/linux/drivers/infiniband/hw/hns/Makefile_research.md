# Research: sources/linux/drivers/infiniband/hw/hns/Makefile

## Purpose
This Makefile builds the Hisilicon RoCE hardware v2 driver module and wires the HNS RoCE source files into the kernel build when `CONFIG_INFINIBAND_HNS_HIP08` is enabled.

## Important APIs/Data Structures
- `ccflags-y` adds include paths for HNS3 common, PF, and top-level Ethernet driver headers plus the local HNS RoCE directory.
- `hns-roce-hw-v2-objs` lists the driver object composition, including command, AH, HEM, MR, QP, CQ, allocation, doorbell, SRQ, restrack, debugfs, hardware v2, and bonding objects.
- `obj-$(CONFIG_INFINIBAND_HNS_HIP08)` emits `hns-roce-hw-v2.o`.

## Control Flow
The kernel build system accumulates the named object files into `hns-roce-hw-v2.o`. Conditional inclusion is controlled entirely by the Kconfig symbol.

## Dependencies
The explicit include paths show a compile-time dependency on HNS3 netdev/client definitions, especially for hardware v2 and bonding paths. The object list depends on symbols shared through `hns_roce_device.h`, `hns_roce_cmd.h`, `hns_roce_hem.h`, `hns_roce_bond.h`, and hardware-specific headers.

## Integration Points
This file is the local integration point between RDMA core build configuration and the HNS/HNS3 network stack. It determines which implementation files are linked into the module that registers the RDMA device.

## Risks
Object list drift is a build risk: adding a source file without listing it, or listing a source whose symbols no longer resolve, breaks the module. Include path changes in the HNS3 tree can also break this driver's compilation.

## Test/Build Signals
The primary signal is successful construction of `drivers/infiniband/hw/hns/hns-roce-hw-v2.o` under `CONFIG_INFINIBAND_HNS_HIP08=m` or `=y`. Include path problems appear as missing HNS3 header errors.
