# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_lib.c

## Purpose

This file implements the Intel ICE driver's shared VSI support code. It owns software allocation of `struct ice_vsi`, queue and vector sizing, hardware VSI context creation/update/deletion, Tx/Rx ring allocation, RSS/Flow Director setup, traffic-class mapping, interrupt programming, reset rebuild, release/teardown, VLAN zero-filter helpers, default VSI configuration, bandwidth/link controls, feature flags, and small security/context update helpers.

## Important APIs/Data Structures

- VSI lifecycle entry points: `ice_vsi_alloc()`, `ice_vsi_cfg()`, `ice_vsi_setup()`, `ice_vsi_decfg()`, `ice_vsi_release()`, `ice_vsi_delete()`, `ice_vsi_free()`, and `ice_vsi_rebuild()`.
- Queue/ring control APIs: `ice_vsi_start_all_rx_rings()`, `ice_vsi_stop_all_rx_rings()`, `ice_vsi_stop_lan_tx_rings()`, `ice_vsi_stop_xdp_tx_rings()`, `ice_vsi_is_rx_queue_active()`, `ice_vsi_free_tx_rings()`, and `ice_vsi_free_rx_rings()`.
- Configuration helpers program `struct ice_vsi_ctx`, `struct ice_qs_cfg`, `struct ice_tc_cfg`, `struct ice_q_vector`, `struct ice_tx_ring`, `struct ice_rx_ring`, and per-VSI `struct ice_vsi_stats` / `struct ice_ring_stats`.
- RSS support is built around `ice_vsi_set_rss_params()`, `ice_vsi_cfg_rss_lut_key()`, `ice_vsi_manage_rss_lut()`, `ice_vsi_set_rss_flow_fld()`, `ice_vsi_set_vf_rss_flow_fld()`, and the `default_rss_cfgs[]` table.
- Interrupt and moderation APIs include `ice_vsi_cfg_msix()`, `ice_write_intrl()`, `ice_write_itr()`, `ice_set_q_vector_intrl()`, and the MSI-X handlers `ice_msix_clean_rings()` / `ice_msix_clean_ctrl_vsi()`.
- Feature/status helpers include `ice_pf_state_is_nominal()`, `ice_is_safe_mode()`, `ice_is_rdma_ena()`, `ice_is_recovery_mode()`, `ice_is_reset_in_progress()`, `ice_wait_for_reset()`, and `ice_init_feature_support()`.

## Control Flow

- New VSI setup begins in `ice_vsi_setup()`: validate init flags/port info, allocate a slot with `ice_vsi_alloc()`, copy `struct ice_vsi_cfg_params`, run `ice_vsi_cfg()`, add PF safety switch filters, and place the VSI under a scheduler aggregator if needed.
- `ice_vsi_cfg()` delegates most work to `ice_vsi_cfg_def()`, then configures LAN scheduler state with `ice_vsi_cfg_tc_lan()`. Control VSIs also update the owning PF/VF control-VSI index.
- `ice_vsi_cfg_def()` is the central construction path: choose defaults via `ice_vsi_alloc_def()`, allocate stats arrays, reserve Flow Director resources, reserve PF queues, compute RSS and TC parameters, create/update firmware VSI context through `ice_vsi_init()`, initialize VLAN ops, allocate vectors/rings/stats for applicable VSI types, prepare XDP rings if enabled, map rings to vectors, and program RSS defaults.
- `ice_vsi_init()` builds a firmware `ice_vsi_ctx`, assigns PF/VF/VMDQ-like hardware type, applies default switch/security/VLAN/RSS/FD fields, builds queue mappings, and calls either `ice_add_vsi()` for `ICE_VSI_FLAG_INIT` or `ice_update_vsi()` for reconfiguration.
- Runtime pause/resume is split between `ice_dis_vsi()` and `ice_ena_vsi()`. Pause marks `ICE_VSI_NEEDS_RESTART` and closes running PF/SF/control VSIs; resume reopens netdev-backed VSIs or control VSIs if restart was requested.
- Teardown flows through `ice_vsi_release()`: clean RSS state, close rings/IRQs/NAPI, remove LLDP rules when appropriate, deconfigure scheduler/queues/vectors/rings, and delete the hardware/software VSI outside reset recovery.
- Rebuild flows through `ice_vsi_rebuild()`: lock XDP state, resize stat arrays, deconfigure, run the default configuration path again, preserve/restore coalesce settings, reconfigure LAN scheduler state, and clear `ICE_VSI_REBUILD_PENDING`.
- TC reconfiguration through `ice_vsi_cfg_tc()` computes enabled TCs, updates queue maps with either default or mqprio channel layout, sends an AQ VSI update, reconfigures LAN scheduler queues, and updates netdev TC mapping.

## Dependencies

- Local ICE driver headers: `ice.h`, `ice_base.h`, `ice_flow.h`, `ice_lib.h`, `ice_fltr.h`, `ice_dcb_lib.h`, `ice_type.h`, and `ice_vsi_vlan_ops.h`.
- Hardware/admin-queue functions and registers: `ice_add_vsi()`, `ice_update_vsi()`, `ice_free_vsi()`, `ice_cfg_vsi_lan()`, `ice_rm_vsi_lan_cfg()`, `ice_cfg_dflt_vsi()`, `ice_cfg_vsi_bw_lmt_per_tc()`, `rd32()`, `wr32()`, `GLINT_*`, `QRX_*`, `QINT_*`, and `GLV_*`.
- Queue/vector helpers implemented elsewhere: `__ice_vsi_get_qs()`, `ice_vsi_alloc_q_vectors()`, `ice_vsi_free_q_vectors()`, `ice_vsi_map_rings_to_vectors()`, `ice_fill_txq_meta()`, `ice_vsi_stop_tx_ring()`, `ice_vsi_ctrl_one_rx_ring()`, and `ice_vsi_wait_one_rx_ring()`.
- Linux networking/kernel facilities: netdev TC APIs, NAPI APIs, MSI-X IRQ management, rtnl locking, wait queues, mutexes, RCU freeing, `u64_stats_sync`, devlink params, bitmaps, PCI MSI-X dynamic allocation, and ethtool-visible RSS/coalesce concepts.
- Cross-feature dependencies include DCB, SR-IOV/VF state, ADQ/mqprio channels, XDP, LLDP filters, LAG switchdev checks, PTP timestamp state, RDMA scheduler cleanup, VLAN mode helpers, and GNSS/CGU/clock hardware feature probing.

## Integration Points

- PF/VF/SF/control/channel/loopback VSI users all share this code, but each type gets different queue counts, RSS table type, firmware context type, vector allocation, and teardown behavior.
- Netdev integration happens through NAPI registration/queue association, `ice_open_internal()`, `ice_down()`, TC queue/prio mapping, link speed queries, and ring stats consumed by netdev/ethtool paths.
- Firmware integration is extensive: VSI add/update/free, scheduler aggregator movement, LAN/RDMA scheduler configuration, default forwarding VSI filters, RSS profile programming, link restart, and bandwidth-limit AQ commands.
- Switch/filter integration covers Flow Director resource accounting, LLDP Tx/Rx rules, pause-frame drops, VLAN zero filters, promiscuous cleanup, default forwarding VSI state, and local loopback/security flags.
- Reset handling integrates with PF state bits and a reset wait queue; callers can use `ice_wait_for_reset()` while rebuild paths reconstruct VSI hardware state from cached software configuration.
- Feature gating is centralized for hardware capabilities such as DSCP, PHY recovered clock, CGU, SMA control, GNSS, mailbox limiting, GCS, and txtime.

## Risks

- Lifecycle ordering is fragile: queues, stat arrays, q_vectors, hardware VSI context, scheduler config, rings, XDP rings, RSS state, filters, and IRQ/NAPI associations must be unwound in the right order on each failure path.
- Several operations intentionally ignore non-fatal RSS/filter programming failures so traffic can still arrive on a default queue; this improves availability but can mask partial feature loss.
- Reset/rebuild and XDP changes share `vsi->xdp_state_lock`; missing this lock around future rebuild-affecting changes could race ring allocation and XDP ring ownership.
- TC/mqprio queue mapping must stay within allocated Tx/Rx queue counts and keep VF Tx/Rx counts aligned. Incorrect offsets or counts can produce firmware update failures or wrong netdev queue exposure.
- Stats structures are RCU-freed and accessed through `u64_stats_sync`; changes to stat array resizing or ring teardown need careful reader/writer lifetime handling.
- Direct register writes for interrupt moderation, queue interrupt causes, Rx descriptor context, and queue enable state assume valid PF queue maps; stale maps during teardown or rebuild would be high risk.
- Some feature helpers depend on hardware IDs and netlist probes, so new device support may silently miss capabilities unless this table is updated.

## Test/Build Signals

- Build signals: this file must compile with all referenced ICE subsystems enabled and must match prototypes in `ice_lib.h`; type coverage includes PF, VF, SF, CTRL, CHNL, and LB VSI paths.
- Setup signal: successful `ice_vsi_setup()` should allocate a VSI slot, program firmware context, reserve queue maps, allocate rings/vectors/stats, configure LAN scheduler state, and optionally program RSS/filter defaults.
- Runtime signal: packet I/O requires Rx rings to enable through `ice_vsi_start_all_rx_rings()`, Tx rings to stop cleanly through `ice_vsi_stop_lan_tx_rings()`, MSI-X mappings to be visible via configured q_vectors, and NAPI queue associations to track netdev queues.
- Reset signal: `ice_vsi_rebuild()` should preserve coalesce settings, restore queue/ring resources, and clear `ICE_VSI_REBUILD_PENDING`; failures during non-init rebuild may schedule a PF reset.
- Feature signal: ethtool/netdev operations around RSS LUT/key, TC/mqprio, coalesce, VLAN pruning, FCS/CRC stripping, link toggling, and min/max Tx rate exercise distinct exported helpers.
- Failure signal: kernel logs from `dev_err()`, `dev_warn()`, and `dev_dbg()` identify allocation failures, firmware AQ update failures, invalid queue counts, link ownership conflicts, LLDP filter fallback, and bandwidth validation errors.
