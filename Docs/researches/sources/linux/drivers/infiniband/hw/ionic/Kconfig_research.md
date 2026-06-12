# Research: sources/linux/drivers/infiniband/hw/ionic/Kconfig

## Purpose

`Kconfig` adds the configuration symbol that controls compilation of the AMD Pensando Ionic RDMA/RoCE driver.

## Important APIs/Data Structures

- `config INFINIBAND_IONIC` is a tristate symbol named "AMD Pensando DSC RDMA/RoCE Support".
- It depends on `NETDEVICES`, `ETHERNET`, `PCI`, `INET`, and the base `IONIC` network driver.
- Help text identifies the supported hardware family as AMD Pensando Distributed Services Cards and states that the module name is `ionic_rdma`.

## Control Flow

There is no runtime control flow. During kernel configuration, selecting `INFINIBAND_IONIC=y` builds the driver into the kernel and `=m` builds it as a module, subject to dependency satisfaction. If dependencies are absent, the symbol is unavailable.

## Dependencies

The symbol explicitly depends on networking, Ethernet, PCI, IP networking, and the Ionic Ethernet driver. The Makefile uses this symbol to include `ionic_rdma.o`.

## Integration Points

This Kconfig entry is the user-visible switch that enables the Ionic RDMA files in this directory. It integrates with the RDMA hardware-driver Kconfig hierarchy and with module packaging under the name `ionic_rdma`.

## Risks

- Missing dependency declarations would allow build attempts without required base networking or PCI APIs.
- Overly strict dependencies would hide the RDMA driver on valid platforms.
- The RDMA driver depends on the base Ionic Ethernet driver's exported interfaces, so the `IONIC` dependency is required for link correctness.

## Test/Build Signals

Configuration tests should verify that `INFINIBAND_IONIC` appears only when all dependencies are enabled and that both built-in and module selections feed the Makefile. A successful module build should produce `ionic_rdma.ko`.
