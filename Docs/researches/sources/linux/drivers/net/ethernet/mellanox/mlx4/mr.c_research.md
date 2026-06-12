# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/mr.c

## Purpose

`mr.c` implements mlx4 memory translation and memory key management for memory regions (MRs), memory windows (MWs), memory translation table (MTT) ranges, and memory protection table (MPT) hardware state. It bridges higher-level RDMA/users of `struct mlx4_mr`, `struct mlx4_mw`, and `struct mlx4_mtt` to firmware commands and ICM-backed tables.

## Important APIs and Data Structures

- `struct mlx4_mtt`: stores MTT allocation `order`, `offset`, and `page_shift`; `order < 0` represents a physical/no-MTT mapping.
- `struct mlx4_mr`: tracks MR metadata (`iova`, `size`, `pd`, `access`, `key`, `enabled`) plus its `struct mlx4_mtt`.
- `struct mlx4_mw`: tracks MW key, PD, type, and hardware/software enable state.
- `struct mlx4_mpt_entry`: mailbox/table format written to hardware with key, PD flags, address, length, MTT address, flags, and optional fast-reg settings.
- `struct mlx4_buddy`: local buddy allocator used for MTT segments, protected by `buddy->lock`.
- Exported allocation and lifecycle APIs include `mlx4_mtt_init`, `mlx4_mtt_cleanup`, `mlx4_mr_alloc`, `mlx4_mr_enable`, `mlx4_mr_free`, `mlx4_write_mtt`, `mlx4_buf_write_mtt`, `mlx4_mw_alloc`, `mlx4_mw_enable`, `mlx4_mw_free`, and `mlx4_SYNC_TPT`.
- Hardware MPT editing APIs include `mlx4_mr_hw_get_mpt`, `mlx4_mr_hw_write_mpt`, `mlx4_mr_hw_put_mpt`, `mlx4_mr_hw_change_pd`, and `mlx4_mr_hw_change_access`.

## Control Flow

MTT allocation starts in `mlx4_mtt_init`: zero pages become a physical mapping marker, otherwise the page count is rounded to a power-of-two order and reserved through `mlx4_alloc_mtt_range`. Native devices allocate from the local buddy and map the ICM range with `mlx4_table_get_range`; multifunction devices request resource reservation/mapping through wrapped firmware commands. Cleanup reverses this through `mlx4_free_mtt_range`.

MR allocation reserves an MPT index with `mlx4_mpt_reserve`, initializes `struct mlx4_mr`, and allocates MTTs. `mlx4_mr_enable` maps the MPT ICM entry, builds an MPT mailbox, sets region flags/access/PD/address/length/MTT address, handles physical and fast-register modes, then transitions the entry with `SW2HW_MPT`. Freeing an MR first transitions hardware-owned entries back with `HW2SW_MPT`, then releases MTTs, MPT ICM, and the MPT index.

MTT writes either update native ICM table memory in page-sized chunks with DMA syncs or, for multifunction devices, batch entries into command mailboxes and issue `WRITE_MTT`. `mlx4_buf_write_mtt` derives page DMA addresses from `struct mlx4_buf` and delegates to `mlx4_write_mtt`.

MW allocation is similar to MR key allocation but creates a non-region MPT entry. Type checks are capability-gated, type 2 windows get free/bound-QP/invalidation flags, and freeing transitions hardware state back before releasing ICM and the index.

## Dependencies

- Uses firmware command helpers: `mlx4_cmd`, `mlx4_cmd_box`, `mlx4_cmd_imm`, and command opcodes such as `MLX4_CMD_SW2HW_MPT`, `MLX4_CMD_HW2SW_MPT`, `MLX4_CMD_WRITE_MTT`, and `MLX4_CMD_SYNC_TPT`.
- Uses ICM table helpers: `mlx4_table_get`, `mlx4_table_put`, `mlx4_table_get_range`, `mlx4_table_put_range`, and `mlx4_table_find`.
- Uses resource bitmap helpers for MPT indexes and local buddy allocation for MTT segments.
- Uses Linux allocation, endian, bit, barrier, and DMA sync primitives.
- Relies on `mlx4_is_mfunc` and `mlx4_is_slave` to decide whether work is local or forwarded to the master/resource tracker.

## Integration Points

- RDMA and Ethernet upper layers consume exported MR/MW/MTT APIs to back QPs, CQs, buffers, and user/kernel memory registration.
- `profile.c` determines `dev->caps.num_mpts`, `dev->caps.num_mtts`, MPT base, and MTT base used here.
- QP setup in `qp.c` consumes `mlx4_mtt_addr` when transitioning QPs from reset to init.
- Protection domains allocated in `pd.c` feed into MR/MW PD fields.
- Multifunction resource wrappers use the same resource IDs (`RES_MTT`, `RES_MPT`) as master-side resource management.

## Risks

- MTT buddy allocation and table mapping must unwind together; failing to free either side leaks scarce translation table space.
- MR free can fail if `HW2SW_MPT` reports bound MWs; callers must handle a still-live MR.
- The `mlx4_mr_hw_get_mpt` API requires external serialization, as noted by the source comment, because it changes hardware ownership and returns mutable MPT storage.
- Multifunction paths depend on mailbox lifetime; `mlx4_mr_hw_put_mpt` is required after editing MPT entries obtained from command mailboxes.
- Fast-register behavior is encoded by `page_shift == 0` and `mtt.order >= 0`; accidental misuse can create an MPT with unexpected free/RAE flags.
- The key/index byte rotation helpers (`hw_index_to_key`, `key_to_hw_index`) are central to lookup and release; mismatches can release or modify the wrong MPT.

## Test and Build Signals

- Build coverage should include this driver with RDMA and mlx4 Ethernet support so exported symbols and command opcodes resolve.
- Runtime signals include successful MR/MW allocation, MTT writes, `SW2HW_MPT` and `HW2SW_MPT` command completion, and absence of warnings such as failed MTT frees, failed MPT ICM frees, or bound-MW failures.
- Multifunction/SR-IOV testing should exercise wrapped `ALLOC_RES`/`FREE_RES` paths for `RES_MTT` and `RES_MPT`.
- Stress tests should register/unregister many differently sized memory regions to exercise buddy splitting/merging and MTT chunking across page boundaries.
