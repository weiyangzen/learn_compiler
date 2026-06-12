# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_buffers.c

## Purpose
This file implements Spectrum shared-buffer and port-headroom management. It initializes global shared-buffer pools, per-port pool mappings, ingress/egress TC bindings, multicast buffers, CPU-port buffer defaults, and devlink shared-buffer callbacks. It also owns the headroom reconfiguration helpers used by DCB and pause/PFC paths.

## Important APIs and Data Structures
The central state is `struct mlxsw_sp_sb`, attached to `mlxsw_sp->sb`, with cell size, shared-buffer size, max headroom cells, per-pool records (`struct mlxsw_sp_sb_pr`) and per-port records (`struct mlxsw_sp_sb_port`). Per-port records hold ingress/egress class mappings (`struct mlxsw_sp_sb_cm`) and pool mappings (`struct mlxsw_sp_sb_pm`), each with occupancy snapshots.

`struct mlxsw_sp_sb_vals` describes ASIC-generation defaults: pool descriptors, pool mappings, pool records, multicast mappings, CPU-port mappings, and ingress/egress TC bindings. `mlxsw_sp1_sb_vals` and `mlxsw_sp2_sb_vals` select different default tables. `struct mlxsw_sp_sb_ops` provides ASIC-specific internal-headroom sizing through `int_buf_size_get`, with `mlxsw_sp1_sb_ops`, `mlxsw_sp2_sb_ops`, and `mlxsw_sp3_sb_ops`.

Exported or cross-file APIs include `mlxsw_sp_cells_bytes()`, `mlxsw_sp_bytes_cells()`, `mlxsw_sp_hdroom_prios_reset_buf_idx()`, `mlxsw_sp_hdroom_bufs_reset_lossiness()`, `mlxsw_sp_hdroom_bufs_reset_sizes()`, `mlxsw_sp_hdroom_configure()`, global/port buffer init and fini functions, and devlink SB callbacks such as `mlxsw_sp_sb_pool_get/set()`, `mlxsw_sp_sb_tc_pool_bind_get/set()`, and occupancy snapshot/clear/get functions.

## Control Flow
Global initialization begins in `mlxsw_sp_buffers_init()`: it validates core resources (`CELL_SIZE`, `GUARANTEED_SHARED_BUFFER`, `MAX_HEADROOM_SIZE`), allocates `mlxsw_sp->sb`, initializes per-port bookkeeping, writes pool records, CPU class mappings, CPU pool mappings, multicast mappings, and finally registers the devlink shared buffer. Cleanup unregisters devlink SB and frees per-port/per-pool allocations.

Port initialization in `mlxsw_sp_port_buffers_init()` allocates `port->hdroom`, calls `mlxsw_sp_port_headroom_init()` to build initial lossy DCB-mode headroom, then initializes per-port class mappings and pool mappings. Headroom configuration is staged by `__mlxsw_sp_hdroom_configure()`: program non-zero buffers first, update priority-to-buffer mapping, then shrink buffers that should become zero, and finally update the internal buffer. Rollback paths restore prior state if any register write fails.

Pool and TC configuration writes are thin wrappers around hardware registers: SBPR for pool records, SBCM for class mappings, SBPM for pool mappings, SBMM for multicast, PBMC/PPTB/SBIB for port headroom. Devlink callbacks translate user-facing bytes and thresholds to cells or dynamic alpha values and then write the same registers.

Occupancy collection uses `mlxsw_sp_sb_occ_snapshot()` and `mlxsw_sp_sb_occ_max_clear()`. They batch SBSR queries by port page and record count, while per-port pool occupancy is queried or cleared via SBPM transactions in the same bulk list.

## Dependencies
The file depends on `spectrum.h` for `struct mlxsw_sp`, `struct mlxsw_sp_port`, and `struct mlxsw_sp_hdroom`; `core.h` for resource queries and port limits; `port.h` for port constants and frame overhead; and `reg.h` for all hardware register pack/unpack helpers. It also depends on devlink shared-buffer APIs, DCB constants from `linux/dcbnl.h`, and netlink extack reporting.

## Integration Points
DCB code calls the headroom reset/configure helpers when ETS, PFC, or buffer settings change. EtHTool pause handling also uses the same headroom path before programming pause in PFCC. Spectrum core init selects the appropriate `sb_vals` and `sb_ops` tables before invoking buffer init. Devlink uses the exported SB callbacks to expose pool sizes, per-port thresholds, TC bindings, and occupancy counters.

## Risks
Cell/byte conversion is central; off-by-one errors can overrun the hardware max-headroom budget or under-allocate lossless headroom. Dynamic threshold conversion uses a fixed offset between devlink threshold and hardware alpha, so incorrect mode checks can misreport thresholds. CPU-port ingress limitations are special-cased in occupancy paths and must remain aligned with hardware behavior.

The source snapshot contains duplicated-looking lines in a few initializer areas, such as a repeated `.prs` assignment in `mlxsw_sp1_sb_vals`, and an apparent repeated fragment near the control-traffic buffer size expression. These are documentation risks for this snapshot because they would be build-sensitive if present in compiled code.

## Test and Build Signals
Useful build signals are successful compilation of the mlxsw Spectrum driver and no warnings around duplicate initializers or malformed expressions. Runtime signals include `devlink sb` pool/TC bind operations succeeding, occupancy snapshot and max-clear returning sensible byte values, DCB/PFC/pause changes not causing unexpected drops, and init/fini paths completing without `WARN_ON()` from non-empty occupancy or invalid CPU-port operations.
