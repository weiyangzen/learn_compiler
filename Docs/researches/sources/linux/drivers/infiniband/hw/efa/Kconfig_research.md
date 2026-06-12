# Research: sources/linux/drivers/infiniband/hw/efa/Kconfig

## Purpose
`Kconfig` declares the build-time configuration option for the Amazon Elastic Fabric Adapter RDMA driver.

## Important APIs/Data Structures
- `config INFINIBAND_EFA` is a tristate option named "Amazon Elastic Fabric Adapter (EFA) support".
- The option depends on `PCI_MSI`, `64BIT`, non-big-endian CPUs, and `INFINIBAND_USER_ACCESS`.
- Help text states that module builds produce a module named `efa`.

## Control Flow
There is no runtime control flow. During kernel configuration, selecting this option enables the EFA driver build if all dependency symbols are satisfied.

## Dependencies
The driver requires PCI MSI support, 64-bit little-endian architecture, and RDMA userspace access support. These dependencies match the driver model in the adjacent source files, which use PCI/MSI-X vectors, DMA address handling, and user mmap/uverbs paths.

## Integration Points
The symbol is consumed by the EFA `Makefile` through `obj-$(CONFIG_INFINIBAND_EFA) += efa.o`. It integrates into the broader RDMA hardware driver menu.

## Risks
The dependency set excludes big-endian systems and 32-bit systems; attempts to enable EFA there are intentionally blocked. Missing `INFINIBAND_USER_ACCESS` prevents the driver from building even if only kernel verbs were desired.

## Test/Build Signals
Configuration tests should verify that `CONFIG_INFINIBAND_EFA=m` builds `efa.ko` and that unmet dependency combinations hide or disable the option. The source itself is valid Kconfig syntax with SPDX and help text.
