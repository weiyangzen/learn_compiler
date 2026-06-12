# Research: sources/linux/drivers/infiniband/hw/irdma/Kconfig

## Purpose
`Kconfig` declares the build-time configuration option for the Intel RDMA driver, `INFINIBAND_IRDMA`. It controls whether the `irdma` module is unavailable, built-in, or built as a module.

## Important APIs/Data Structures
The key symbol is `config INFINIBAND_IRDMA`, a tristate option labeled "Intel(R) Ethernet Protocol Driver for RDMA". It declares dependencies on `INET`, `IPV6 || !IPV6`, `PCI`, and the Ethernet drivers `IDPF`, `ICE`, and `I40E`. It selects `GENERIC_ALLOCATOR`, `AUXILIARY_BUS`, and `CRC32`.

## Control Flow
Kconfig has declarative control flow. The symbol is visible only when its dependencies are satisfied. When enabled, it causes the Makefile's `obj-$(CONFIG_INFINIBAND_IRDMA)` line to include the `irdma.o` aggregate object in the kernel build.

## Dependencies
The dependency set indicates that this RDMA driver is tied to PCI networking devices and requires the Intel Ethernet support stack. `INET` is needed for TCP/IP connection management, optional IPv6 is allowed either enabled or absent, and selected helper subsystems provide auxiliary bus registration, CRC support, and generic allocation services.

## Integration Points
The Kconfig symbol integrates with `sources/linux/drivers/infiniband/hw/irdma/Makefile`. It also gates compilation of `cm.c` and `cm.h` users because those files are part of `irdma-objs`. The help text documents supported hardware families: IPU E2000, E810, and X722, with RoCEv2 and/or iWARP support.

## Risks
The strict dependency on multiple Ethernet drivers means IRDMA cannot be selected unless all listed provider drivers are available, which may be intentional for this tree but affects build coverage. Changes to provider-driver names or auxiliary bus requirements must be reflected here or the module will disappear from configurations.

## Test/Build Signals
Configuration tests should verify that `CONFIG_INFINIBAND_IRDMA=m` or `y` is selectable with the required networking and Intel Ethernet symbols. Build signals are that enabling the symbol compiles `irdma.o` and disabling it omits the object cleanly.
