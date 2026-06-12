# Research: sources/linux/drivers/infiniband/hw/erdma/Kconfig

## Purpose
This Kconfig entry controls whether the Alibaba Elastic RDMA Adapter driver is built into the kernel, built as module `erdma`, or omitted.

## Important APIs/Data Structures
- Defines `config INFINIBAND_ERDMA` as a tristate option named "Alibaba Elastic RDMA Adapter (ERDMA) support".
- Declares dependencies on `PCI_MSI`, `64BIT`, `INFINIBAND_ADDR_TRANS`, and `INFINIBAND_USER_ACCESS`.
- Help text identifies the driver as Alibaba cloud Elastic RDMA Adapter support.

## Control Flow
There is no runtime control flow. Kconfig selection controls whether the Makefile's `obj-$(CONFIG_INFINIBAND_ERDMA)` rule compiles and links the ERDMA driver.

## Dependencies
- Requires PCI MSI support for interrupt delivery.
- Requires a 64-bit kernel, RDMA address translation, and user access support.
- Integrates with the kernel's InfiniBand/RDMA Kconfig tree.

## Integration Points
- Enables `sources/linux/drivers/infiniband/hw/erdma/Makefile` to produce `erdma.o`.
- Controls availability of the PCI driver and RDMA device operations implemented in the ERDMA C files.

## Risks
- Missing dependencies would produce build or runtime failures, so the option is guarded rather than freely selectable.
- The help text is user-visible; stale descriptions can confuse kernel configuration users.

## Test/Build Signals
- Build signal is `CONFIG_INFINIBAND_ERDMA=m` producing the `erdma` module or `=y` linking it built-in.
- Dependency resolution in menuconfig/Kconfig prevents selection on unsupported configurations.
