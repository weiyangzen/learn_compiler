# Research: sources/linux/drivers/infiniband/hw/ocrdma/Kconfig

## Purpose
This Kconfig entry exposes the Emulex OneConnect RoCE low-level driver as a selectable InfiniBand/RDMA hardware provider.

## Important APIs and Data Structures
The key symbol is `CONFIG_INFINIBAND_OCRDMA`, a tristate option named "Emulex One Connect HCA support". It declares dependencies on Ethernet, network devices, PCI, and INET, and selects the Emulex network vendor and BE2NET support.

## Control Flow
Kconfig has no runtime flow. During kernel configuration, enabling this symbol allows the OCRDMA objects in the Makefile to be compiled built-in or as a module. Its selected BE2NET dependency reflects OCRDMA's reliance on the Emulex NIC driver stack.

## Dependencies
The symbol depends on `ETHERNET`, `NETDEVICES`, `PCI`, and `INET`; it selects `NET_VENDOR_EMULEX` and `BE2NET`.

## Integration Points
The Makefile builds `ocrdma.o` when `CONFIG_INFINIBAND_OCRDMA` is enabled. The resulting module integrates with the RDMA subsystem and the Emulex network driver.

## Risks
Incorrect dependencies could allow building without required networking or PCI infrastructure. The `select BE2NET` relationship is important because OCRDMA includes BE/RoCE shared interfaces.

## Test and Build Signals
Configuration tests should verify `INFINIBAND_OCRDMA=m` and `=y` builds pull in BE2NET. A successful build of `drivers/infiniband/hw/ocrdma/ocrdma.o` is the main signal.
