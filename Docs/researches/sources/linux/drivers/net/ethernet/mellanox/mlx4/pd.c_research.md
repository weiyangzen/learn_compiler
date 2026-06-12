# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/pd.c

## Purpose

`pd.c` manages mlx4 protection domains, XRCD identifiers, user access regions (UARs), and BlueFlame (BF) register slices. It provides low-level resource allocation APIs used by RDMA and networking paths to isolate memory access, expose doorbell pages, and obtain write-combining BF buffers.

## Important APIs and Data Structures

- `mlx4_pd_alloc` / `mlx4_pd_free`: allocate and free PD numbers from `priv->pd_bitmap`.
- `__mlx4_xrcd_alloc`, `mlx4_xrcd_alloc`, `__mlx4_xrcd_free`, `mlx4_xrcd_free`: manage XRCD identifiers locally or through multifunction resource commands.
- `mlx4_init_pd_table`, `mlx4_cleanup_pd_table`, `mlx4_init_xrcd_table`, `mlx4_cleanup_xrcd_table`: initialize and tear down bitmap allocators.
- `struct mlx4_uar`: stores UAR index, PFN, regular mapping, BF write-combining mapping, and BF list linkage.
- `mlx4_uar_alloc` / `mlx4_uar_free`: allocate UAR pages and calculate PFNs from PCI BAR 2.
- `struct mlx4_bf`: records a BF UAR pointer, register pointer, buffer size, and current offset.
- `mlx4_bf_alloc` / `mlx4_bf_free`: allocate sub-page BF registers from mapped UARs using `free_bf_bmap`.
- `mlx4_init_uar_table` / `mlx4_cleanup_uar_table`: initialize UAR bitmap while preserving firmware-reserved entries.

## Control Flow

PD allocation is a direct bitmap operation over `pd_bitmap`, with initialization sized from `dev->caps.num_pds` and `dev->caps.reserved_pds`. XRCD allocation mirrors this locally but switches to wrapped `ALLOC_RES`/`FREE_RES` commands when the device is multifunction, allowing the master to arbitrate XRCD resources.

UAR allocation reserves an index from `uar_table.bitmap`. Native devices use the index directly as a BAR page offset; slaves fold the index modulo the visible BAR2 length divided by UAR page size. The PFN is derived from PCI BAR2 start plus that offset.

BF allocation serializes on `priv->bf_mutex`. If an existing UAR in `bf_list` has free BF slots, the first one is reused. Otherwise, the code verifies enough UARs remain beyond `MLX4_NUM_RESERVED_UARS`, allocates a `struct mlx4_uar`, allocates the UAR index, maps the normal page with `ioremap`, maps the write-combining BF page with `io_mapping_map_wc`, and adds it to `bf_list`. It then finds a free BF slot with `ffz`, marks the bit, and computes `bf->reg` by slot times `dev->caps.bf_reg_size`. If the page is full, it is removed from the available list.

BF free computes the slot index from `bf->reg`, clears the bit, and either destroys the entire UAR when all slots are free or re-adds it to `bf_list` when it becomes available again.

## Dependencies

- Depends on mlx4 bitmap helpers (`mlx4_bitmap_init`, `mlx4_bitmap_alloc`, `mlx4_bitmap_free`, `mlx4_bitmap_avail`, `mlx4_bitmap_cleanup`).
- Uses command wrappers and resource IDs for XRCD handling in multifunction mode.
- Uses PCI BAR helpers (`pci_resource_start`, `pci_resource_len`), `ioremap`/`iounmap`, and `io_mapping_map_wc`/`io_mapping_unmap`.
- Uses `priv->bf_mapping`, `priv->bf_mutex`, and `priv->bf_list`, which must be initialized elsewhere in mlx4 device setup.
- Uses capability fields such as `num_uars`, `reserved_uars`, `uar_page_size`, `bf_reg_size`, and `bf_regs_per_page`.

## Integration Points

- PD numbers are consumed by MR/MW setup in `mr.c` and QP resources in higher-level RDMA code.
- XRCD numbers support extended reliable connected domains for RDMA verbs.
- UARs and BF buffers are used by send/doorbell paths that need MMIO access to device queues.
- The UAR table initialization depends on reserved UAR calculations from device capabilities and must run before UAR/BF allocation.
- Multifunction XRCD allocation integrates with the master resource tracker through `RES_XRCD`.

## Risks

- BF allocation has multiple resource stages; each failure path must release mappings, UAR allocation, and heap memory in the right order.
- The UAR index modulo operation for slaves assumes BAR2 exposure and UAR page sizing are consistent with firmware configuration.
- `free_bf_bmap` uses bit operations sized by `bf_regs_per_page`; invalid capability values could overflow the bitmask model.
- `mlx4_bf_free` silently returns if `bf->uar` or `bf_map` is missing, so callers may not notice partially initialized BF objects.
- UAR table initialization rejects devices with only reserved UAR pages; this is a hard probe/init failure path.

## Test and Build Signals

- Build signals include successful resolution of PCI, io-mapping, and mlx4 bitmap/resource symbols.
- Runtime smoke tests should allocate/free PDs, XRCDs, UARs, and BF buffers repeatedly and verify no warnings or leaks occur.
- SR-IOV testing should cover XRCD allocation and release through wrapped commands and UAR PFN calculation for slaves.
- BF stress should allocate enough BF slots to fill and empty UAR pages, validating list removal/re-addition and unmap/free behavior.
