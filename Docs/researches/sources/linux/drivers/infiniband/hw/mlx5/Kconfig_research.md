# Research: sources/linux/drivers/infiniband/hw/mlx5/Kconfig

## Purpose
`Kconfig` defines the kernel configuration symbol that enables the mlx5 InfiniBand/RDMA provider for Mellanox fifth-generation ConnectX-family adapters.

## Important APIs/Data Structures
- `config MLX5_INFINIBAND` is a tristate option, allowing built-in, module, or disabled builds.
- The option depends on `NETDEVICES`, `ETHERNET`, `PCI`, and `MLX5_CORE`.
- The help text describes low-level InfiniBand protocol support for Mellanox Connect-IB PCIe HCAs.

## Control Flow
There is no runtime control flow. During kernel configuration, this symbol becomes selectable only if its dependencies are enabled. Kbuild later uses the symbol to include or omit `mlx5_ib.o`.

## Dependencies
The option depends on networking, Ethernet, PCI bus support, and the mlx5 core driver. The adjacent `Makefile` consumes `CONFIG_MLX5_INFINIBAND`.

## Integration Points
This file is the configuration gate for all mlx5 RDMA provider objects in this directory, including address handles, command wrappers, congestion debugfs, counters, QPs, CQs, MRs, SRQs, and user-access extensions selected by other Kconfig symbols.

## Risks
Missing or stale dependencies can permit configurations where the RDMA provider compiles without required mlx5 core, PCI, or network support. The help text is narrow relative to the broader RoCE/user verbs functionality in the object list, so it may not fully describe all enabled behavior.

## Test/Build Signals
Configuration tests should show `CONFIG_MLX5_INFINIBAND` unavailable when `MLX5_CORE` or PCI/network dependencies are disabled, and available as `y` or `m` when they are enabled. Build tests should confirm that selecting this symbol causes `drivers/infiniband/hw/mlx5/Makefile` to link `mlx5_ib.o`.
