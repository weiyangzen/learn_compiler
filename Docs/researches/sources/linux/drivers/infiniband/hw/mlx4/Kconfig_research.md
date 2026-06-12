# Research: sources/linux/drivers/infiniband/hw/mlx4/Kconfig

## Purpose
This file defines the build-time option for the Mellanox ConnectX mlx4 InfiniBand driver.

## Important APIs/data structures
- `config MLX4_INFINIBAND` is a tristate option labelled `Mellanox ConnectX HCA support`.
- It depends on `NETDEVICES`, `ETHERNET`, `PCI`, and `INET`.
- It selects `NET_VENDOR_MELLANOX` and `MLX4_CORE`.

## Control flow
Kconfig exposes the option only when the required network, Ethernet, PCI, and Internet protocol support exists. Selecting the option pulls in the mlx4 core driver and lets the Makefile link the mlx4 IB provider object.

## Dependencies
The source files depend on mlx4 core device commands/resources, RDMA core, InfiniBand MAD/CM/SA support, PCI devices, and network-layer RoCE support. This entry captures the core hardware dependency through `MLX4_CORE`.

## Integration points
`CONFIG_MLX4_INFINIBAND` controls the Makefile rule that builds `mlx4_ib.o` from the mlx4 IB translation units.

## Risks
The option ensures mlx4 core is present but does not guarantee runtime hardware capabilities such as SR-IOV, RoCE, or specific CQE sizes. Those are handled by capability checks in source.

## Test/build signals
Expected build signal is `CONFIG_MLX4_INFINIBAND=m` or `y` producing the mlx4 IB provider. Runtime signal is successful mlx4 core device binding and RDMA device registration.
