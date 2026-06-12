# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/en_cq.c

## Purpose
This file provides Ethernet-specific completion queue lifecycle on top of the mlx4 core CQ allocator. It allocates CQ memory resources, activates CQs with EQ/IRQ/NAPI bindings, deactivates CQs, updates moderation, and arms interrupts.

## Important APIs/Data Structures
Important APIs are `mlx4_en_create_cq()`, `mlx4_en_activate_cq()`, `mlx4_en_destroy_cq()`, `mlx4_en_deactivate_cq()`, `mlx4_en_set_cq_moder()`, and `mlx4_en_arm_cq()`. It uses `struct mlx4_en_priv`, `struct mlx4_en_dev`, `struct mlx4_en_cq`, `struct mlx4_cq`, and hardware queue resources from `alloc.c`.

## Control Flow
Creation allocates the CQ structure on a NUMA node, computes buffer size, temporarily sets the PCI device NUMA node, and allocates hardware queue resources. Activation initializes doorbell records and buffer memory, assigns or reuses EQ vectors, determines IRQ affinity, adjusts RX CQ size to the actual RX ring size, enables timestamping if configured, calls `mlx4_cq_alloc()`, and wires callbacks/NAPI based on CQ type. Deactivation removes NAPI for TX/RX CQs and frees the core CQ. Destruction frees hardware queue resources and releases RX EQ vectors.

## Dependencies
The file depends on mlx4 CQ/QP/cmd headers, NAPI APIs, IRQ affinity helpers, EQ assignment helpers, timestamp configuration in `mlx4_en_priv`, and `mlx4_en.h`.

## Integration Points
It integrates `alloc.c` hardware queue resources with `cq.c` core CQ allocation. It connects completions to Ethernet pollers such as `mlx4_en_poll_tx_cq()` and `mlx4_en_poll_rx_cq()`, and interrupt callbacks such as `mlx4_en_tx_irq()` and `mlx4_en_rx_irq()`.

## Risks
EQ assignment unwind must release only vectors actually assigned. TX CQs reuse RX CQ vectors, so RX CQ activation ordering matters. `TX_XDP` intentionally skips NAPI setup because it is shared with RX; callers must preserve that relationship. NUMA node changes around allocation must be restored on all paths.

## Test/Build Signals
Build should catch callback signature drift and NAPI API availability. Runtime tests should cover RX, TX, and TX_XDP activation/deactivation, timestamp-enabled CQ allocation, moderation changes, IRQ affinity, EQ release, and resource cleanup after allocation failures.
