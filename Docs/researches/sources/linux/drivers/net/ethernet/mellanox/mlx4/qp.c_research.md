# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/qp.c

## Purpose

`qp.c` manages mlx4 queue pair lifecycle, hardware state transitions, QP number allocation zones, QP lookup/event reference handling, special QP configuration, QP update commands, and helper transitions to ready state. It is the central file for mapping software `struct mlx4_qp` objects to firmware QP context resources.

## Important APIs and Data Structures

- `struct mlx4_qp`: contains QPN, event callback, refcount, and completion used by event and free paths.
- `struct mlx4_qp_table`: private table with spinlock, ICM tables, zone allocator, bitmap storage, RDMARC state, and special QP metadata.
- `struct mlx4_qp_context`: firmware QP context written/read through command mailboxes.
- `mlx4_put_qp`, `mlx4_qp_event`, `mlx4_qp_lookup`, `mlx4_qp_alloc`, `mlx4_qp_remove`, and `mlx4_qp_free`: object lifetime and lookup APIs.
- `mlx4_qp_modify`, `mlx4_qp_to_ready`, and `mlx4_qp_query`: hardware state transition/query helpers.
- `mlx4_qp_reserve_range`, `__mlx4_qp_reserve_range`, `mlx4_qp_release_range`, and `__mlx4_qp_release_range`: QPN range allocation APIs.
- `mlx4_update_qp`: sends `MLX4_CMD_UPDATE_QP` for supported mutable attributes such as source MAC index, VLAN strip, rate limit, QoS vport, and source-check loopback.
- `mlx4_init_qp_table` and `mlx4_cleanup_qp_table`: initialize zones, reserved ranges, radix tree, and special QPs.

## Control Flow

QP state changes are driven by `__mlx4_qp_modify`, which maps current/new state pairs to firmware opcodes. Reset transitions use a direct command; other transitions allocate a mailbox, optionally write MTT base/page-size fields for RST-to-INIT, optionally compute RoCE entropy for RTR-to-RTS, copy the context, set `local_qpn`, and issue the command. Master devices also track real/proxy QP0 active state during relevant transitions.

QPN reservation selects a zone based on flags: general, RSS, or raw Ethernet/A0 steering, with a special skip mask for BlueFlame-compatible QPs. Multifunction devices use wrapped `RES_QP` commands, while native devices allocate from the local zone allocator. Release mirrors this and ignores statically reserved QPs.

ICM allocation maps all per-QP context tables in order: QP, AUXC, ALTC, RDMARC, and CMPT. Failure unwinds in reverse order. QP allocation maps ICM, inserts the `struct mlx4_qp` into `dev->qp_table_tree` under lock, initializes refcount/completion, and returns. Removal deletes the radix-tree entry, while free waits for outstanding event references before releasing ICM.

Zone initialization creates a general bitmap, an RSS bitmap, and one or more raw Ethernet subzones that respect BF QPN bit constraints. `mlx4_init_qp_table` computes reserved bottom/top ranges, special QP bases, SR-IOV proxy/tunnel QPs, allocates per-port special QP metadata in multifunction mode, and programs firmware with `CONF_SPECIAL_QP`.

`mlx4_qp_to_ready` applies RST-to-INIT, INIT-to-RTR, and RTR-to-RTS transitions in sequence, updating the context state bits and reporting the last successful state.

## Dependencies

- Uses command helpers and opcodes for QP state transitions, query, update, and special QP configuration.
- Uses `mlx4_mtt_addr` from `mr.c` to populate QP context MTT base fields.
- Uses mlx4 ICM table helpers for QP/AUXC/ALTC/RDMARC/CMPT context mapping.
- Uses mlx4 bitmap and zone allocator helpers for QPN allocation.
- Uses Linux radix tree, spinlocks, refcounts, completions, and endian helpers.
- Depends on capabilities such as `num_qps`, reserved QP counts/bases, allocation masks, steering mode, RoCE v1/v2 support, QoS support, and source-check-loopback support.

## Integration Points

- RDMA and Ethernet upper layers reserve QPNs, allocate QPs, modify QP states, and handle async QP events through this file's exported APIs.
- `profile.c` sets QP table sizes, RDMARC sizing, and device caps consumed during initialization.
- `port.c` uses reserved Ethernet address QP regions and base QPNs for MAC table steering.
- `mr.c` provides MTT addresses needed when QPs transition from reset to init.
- Multifunction master/slave resource handling integrates through wrapped `RES_QP` allocation and special proxy/tunnel QPs.

## Risks

- State transition validation is table-driven; unsupported pairs return `-EINVAL`, so callers must maintain accurate state tracking.
- QP event handling increments the refcount before dropping the table lock and requires the event callback to call `mlx4_put_qp`.
- Zone allocation for raw Ethernet and BF-compatible QPs is intricate and depends on reserved ranges and bit masks; off-by-one errors can overlap reserved QPNs.
- `mlx4_qp_alloc` masks QPNs with `num_qps - 1` in the radix tree, so `num_qps` must be power-of-two and consistent with profile setup.
- `mlx4_update_qp` capability-gates only some attributes; callers must pass supported attribute masks and parameter fields.
- Cleanup must undo `CONF_SPECIAL_QP` and destroy all zone bitmaps; partial initialization failures rely on `err_mem` unwinding.

## Test and Build Signals

- Build should cover exported QP APIs and command constants from `linux/mlx4/qp.h`.
- Runtime tests should reserve/release QPN ranges across general, RSS, raw Ethernet, BF-compatible, native, and multifunction paths.
- QP lifecycle tests should allocate, insert, lookup, receive events, remove, and free while confirming refcount completion behavior.
- State-machine tests should cover valid ready transitions, invalid transitions, SQD events, reset/error transitions, and RoCE entropy population.
- Initialization tests should cover native and SR-IOV devices, special QP base calculation, reserved range overflow, and failure unwinding.
