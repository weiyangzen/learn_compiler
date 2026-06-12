# Research: sources/linux/drivers/net/ethernet/netronome/nfp/abm/qdisc.c

## Purpose
This file maintains the ABM TC qdisc hierarchy and compiles supported `mq` + `red`/`gred` configurations into NFP firmware queue thresholds/actions. It also translates firmware queue statistics into TC qdisc stats and extended RED/GRED stats.

## Important APIs and Data Structures
The public entry points are `nfp_abm_qdisc_offload_update()`, `nfp_abm_setup_root()`, `nfp_abm_setup_tc_red()`, `nfp_abm_setup_tc_mq()`, and `nfp_abm_setup_tc_gred()`.

Internal helpers manage qdisc hierarchy state: `nfp_abm_qdisc_alloc()`, `nfp_abm_qdisc_free()`, `nfp_abm_qdisc_find()`, `nfp_abm_qdisc_replace()`, `nfp_abm_qdisc_destroy()`, `nfp_abm_qdisc_graft()`, `nfp_abm_qdisc_unlink_children()`, and `nfp_abm_qdisc_clear_mq()`.

Offload state is represented by `struct nfp_qdisc` fields from `main.h`: `params_ok`, `offload_mark`, `offloaded`, `use_cnt`, `children`, and per-RED-band threshold/action/stat fields. `NFP_QDISC_UNTRACKED` marks a child qdisc that TC referenced but the driver does not track.

Stats helpers include `nfp_abm_stats_update()`, `nfp_abm_stats_update_red()`, `nfp_abm_stats_update_mq()`, `nfp_abm_stats_init()`, `nfp_abm_stats_calculate()`, and `nfp_abm_stats_red_calculate()`.

## Control Flow
TC root setup adjusts the root qdisc use count, finds the new root by handle, and triggers `nfp_abm_qdisc_offload_update()`.

MQ setup creates a root-capable qdisc with one child slot per hardware queue. Graft operations link queue slots to child qdiscs and refresh offload.

RED setup validates drop/ECN/harddrop/min/max constraints, tracks a single-band RED qdisc, updates child-slot semantics depending on `limit`, and refreshes if the qdisc is attached. GRED setup validates all bands, default band, GRIO/WRED disablement, ECN/drop support, harddrop, and threshold equality, then stores per-band thresholds.

`nfp_abm_qdisc_offload_update()` first marks all thresholds for this link as undefined, clears all qdisc offload marks, compiles the root MQ tree, applies queue levels/actions for valid RED/GRED children, transitions stopped qdiscs through `nfp_abm_qdisc_offload_stop()`, resets undefined firmware thresholds to `NFP_ABM_LVL_INFINITY`, and refreshes stats.

Stats collection is throttled by `NFP_ABM_STATS_REFRESH_IVAL`. RED/GRED stats are read per band/queue from firmware; MQ stats are synthesized by summing unreported child stats. TC gets deltas from current minus previous snapshots.

## Dependencies
The file depends on RTNL-safe radix tree dereference, Linux TC qdisc offload structures (`tc_red_qopt_offload`, `tc_gred_qopt_offload`, `tc_mq_qopt_offload`, `tc_root_qopt_offload`), RED stats structures, NFP app/port/net helpers, and ABM firmware control APIs declared in `main.h`.

## Integration Points
It is called by the ABM app setup-tc path for root, MQ, RED, and GRED commands. It programs firmware via `nfp_abm_ctrl_set_q_lvl()`, `nfp_abm_ctrl_set_q_act()`, and `__nfp_abm_ctrl_set_q_lvl()`. It increments/decrements `nfp_port::tc_offload_cnt` for tracked qdisc ownership and reports TC statistics through the kernel offload callback structures.

## Risks
Qdisc lifetime is delicate because MQ destruction notifications are incomplete during unregister, so `nfp_abm_qdisc_clear_mq()` has special-case cleanup. Incorrect `use_cnt` handling can leave qdiscs offloaded after detach or stop them while still referenced. Firmware programming errors in compile paths are logged but do not abort the whole offload update. Stats deltas depend on preserving backlog across initialization and may be skewed if refresh cadence or offload-stop backlog zeroing changes. Parameter checks intentionally reject many legal software RED/GRED shapes because firmware only supports a narrow subset.

## Test/Build Signals
Compile with TC offload and NFP ABM support. Runtime tests should attach/detach root `mq`, per-queue `red`, and multi-band `gred`, exercise graft and destroy events, query stats/xstats repeatedly, unregister netdevs with MQ present, and verify firmware warnings/errors for unsupported ECN/drop/harddrop/threshold combinations.
