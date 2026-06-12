# Research: sources/linux/drivers/infiniband/hw/mana/Kconfig

## Purpose
This file defines the build-time option for the Microsoft Azure Network Adapter RDMA provider.

## Important APIs/data structures
- `config MANA_INFINIBAND` is a tristate option labelled `Microsoft Azure Network Adapter support`.
- It depends on `NETDEVICES`, `ETHERNET`, `PCI`, and `MICROSOFT_MANA`.

## Control flow
Kconfig dependency resolution exposes the option only when the underlying MANA Ethernet/GDMA support and basic network/PCI infrastructure are present. Enabling it causes kbuild to include the MANA InfiniBand objects through the local Makefile.

## Dependencies
The source files depend on the parent MANA driver, GDMA commands, PCI device context, RDMA core, uverbs, DMA pools, and netdevice integration. This Kconfig entry captures the high-level dependency on `MICROSOFT_MANA`; lower-level RDMA dependencies are expected through the InfiniBand driver tree.

## Integration points
The symbol `CONFIG_MANA_INFINIBAND` controls `obj-$(CONFIG_MANA_INFINIBAND) += mana_ib.o` in the Makefile. The built module registers an auxiliary driver for `mana.rdma` and `mana.eth` devices.

## Risks
Configuration can build the provider only when the parent MANA driver is available. Missing RDMA userspace ABI compatibility or missing Azure hardware support will not be detected at Kconfig time.

## Test/build signals
Expected build signal is `CONFIG_MANA_INFINIBAND=m` or `y` producing `mana_ib.o` from the listed objects. Runtime signal is auxiliary-device probing and RDMA device registration for MANA devices.
