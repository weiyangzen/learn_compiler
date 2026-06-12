# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/pci_irq.c

## Purpose
This file owns mlx5 PCI MSI-X allocation, IRQ pooling, IRQ reference counting, IRQ notifier attachment, SF-specific IRQ pool partitioning, and dynamic VF MSI-X table sizing. It abstracts one physical interrupt as `struct mlx5_irq` and gives EQ code a stable request/release API.

## Important APIs/Data Structures
Key public APIs include `mlx5_get_default_msix_vec_count()`, `mlx5_set_msix_vec_count()`, `mlx5_irq_alloc()`, `mlx5_irq_attach_nb()`, `mlx5_irq_detach_nb()`, `mlx5_ctrl_irq_request()`, `mlx5_ctrl_irq_release()`, `mlx5_irq_request()`, `mlx5_irq_request_vector()`, `mlx5_irq_release_vector()`, `mlx5_irq_table_init()`, `mlx5_irq_table_create()`, `mlx5_irq_table_destroy()`, and `mlx5_irq_table_free_irqs()`. `struct mlx5_irq` contains the notifier chain, affinity mask, formatted IRQ name, MSI map, pool pointer, pool index, and refcount. `struct mlx5_irq_table` groups PF/VF completion/control IRQs and optional SF control/completion pools.

## Control Flow
`mlx5_irq_table_create()` calculates PCI-function vectors from ports, online CPUs, EQ capability, PCI MSI-X count, and SF capacity, then calls `pci_alloc_irq_vectors()` and partitions the result in `irq_pools_init()`. IRQ requests first look up an xarray entry in the selected pool; an existing IRQ gets a refcount bump, otherwise `mlx5_irq_alloc()` obtains a static or dynamic MSI-X vector, sets reverse-map/affinity state, requests the Linux IRQ, and stores it in the pool xarray. IRQ release synchronizes the IRQ then decrements references and frees system resources when the last user exits. `mlx5_irq_table_free_irqs()` is a special shutdown path that drops OS IRQ resources while keeping mlx5 objects alive.

## Dependencies
The file depends on PCI MSI-X APIs, Linux IRQ request/free and affinity APIs, atomic notifier chains, optional `CONFIG_RFS_ACCEL` CPU reverse maps, mlx5 EQ reference conventions, SF capability helpers, and vport capability commands for dynamic VF MSI-X sizing.

## Integration Points
EQ creation attaches notifier blocks to IRQs. SR-IOV setup calls the MSI-X sizing helpers for VFs. SF devices can use parent IRQ tables via `mlx5_irq_table_get()`, and SF control/completion pools are allocated only when SF capacity and vector availability allow them.

## Risks
Reference-count errors can free an IRQ still attached to an EQ or leak dynamic MSI-X vectors. Shutdown paths intentionally separate system IRQ freeing from object lifetime, so double-free hazards are high. SF pool fallback to PF pools is expected but can reduce performance. Dynamic MSI-X programming must respect firmware min/max table sizes and PF/group-manager checks.

## Test/Build Signals
Build with and without `CONFIG_RFS_ACCEL` and `CONFIG_MLX5_SF`. Runtime validation should cover single-vector devices, dynamic MSI-X platforms, static-vector platforms, SF pool creation/fallback, IRQ affinity masks, EQ attach/detach refcounts, and SR-IOV VF MSI-X resizing failures.
