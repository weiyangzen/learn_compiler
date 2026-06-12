# Research: sources/linux/drivers/vdpa/mlx5/net/mlx5_vnet.h

## Purpose
`mlx5_vnet.h` defines the mlx5 vDPA network-driver data structures and debugfs helper prototypes shared between `mlx5_vnet.c` and `debug.c`.

## Important APIs/data structures
`struct mlx5_vdpa_net_resources` stores TIS, transport domain, TIR, RQT, validity, and debugfs dentries. `struct mlx5_vdpa_irq_pool` and `struct mlx5_vdpa_irq_pool_entry` track dynamically allocated MSI-X vectors. `struct mlx5_vdpa_net` embeds `struct mlx5_vdpa_dev` and owns net config, virtqueues, callbacks, resource lock, RX steering state, MAC/VLAN hash table, IRQ pool, debugfs root, and UMEM sizing parameters. `struct macvlan_node` represents one MAC/VLAN steering entry and optional counters.

## Control flow
The header has no runtime flow, but it defines how net-driver code composes the shared core device with network-specific resources. `key2vid()` extracts a VLAN ID from the packed MAC/VLAN lookup key. Debugfs helper prototypes are either real functions or no-op inline stubs depending on steering debug configuration.

## Dependencies
The header depends on `mlx5_vdpa.h` and, through its structs, on Linux debugfs, hlist, vDPA callback, and mlx5 flow types included by users.

## Integration points
`mlx5_vnet.c` uses `struct mlx5_vdpa_net` as its primary device object. `debug.c` uses the same structures to expose TIR, flow-table, and counter state. The conversion macros bridge base `struct mlx5_vdpa_dev` and containing network device state.

## Risks
Because `struct mlx5_vdpa_net` aggregates many lifetimes, teardown ordering must respect resources, debugfs, flow tables, queues, IRQs, and workqueues. Optional debug fields inside `struct macvlan_node` must only be used under the same Kconfig guard as their allocation and removal helpers.

## Test/build signals
Build signals include compiling mlx5 net and debug code with matching structure definitions and with steering debug both enabled and disabled. Runtime signals include correct container conversions, MAC/VLAN table operations, IRQ pool allocation/free, and debugfs helper calls.
