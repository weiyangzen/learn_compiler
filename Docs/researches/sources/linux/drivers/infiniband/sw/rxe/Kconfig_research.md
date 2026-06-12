# Research: sources/linux/drivers/infiniband/sw/rxe/Kconfig

## Purpose
`Kconfig` defines the `RDMA_RXE` kernel configuration option for the software RoCE driver.

## Important APIs/Data Structures
The main symbol is `config RDMA_RXE`, a tristate option labeled "Software RDMA over Ethernet (RoCE) driver". It declares dependencies on `INET`, `PCI`, `INFINIBAND`, `64BIT`, and `INFINIBAND_VIRT_DMA`, and selects `NET_UDP_TUNNEL` and `CRC32`.

## Control Flow
There is no runtime control flow. Kconfig selection determines whether the RXE module is not built, built-in, or built as `rdma_rxe.ko`.

## Dependencies
The dependencies reflect that RXE uses the IP networking stack, RDMA core, virtual DMA mapping, PCI-gated RDMA stack assumptions, UDP tunneling, and CRC32 for ICRC.

## Integration Points
The symbol drives `Makefile` via `obj-$(CONFIG_RDMA_RXE) += rdma_rxe.o`. It also controls optional build inclusion with RDMA subsystem configuration.

## Risks
Incorrect dependencies can allow builds without required networking/RDMA primitives or hide the driver on supported systems. The `64BIT` dependency limits coverage on 32-bit platforms, which matters because user ABI comments elsewhere mention layout differences.

## Test/Build Signals
Build signals are Kconfig visibility, `CONFIG_RDMA_RXE=m/y`, and successful compilation of `rdma_rxe`. Runtime signal is availability of the `rxe` RDMA link type after module load.
