# Research: sources/linux/drivers/net/ethernet/netronome/nfp/abm/main.h

## Purpose
This header defines the shared data model and cross-file API for the Netronome NFP ABM application. ABM handles queue-band threshold programming, ECN/drop action selection, priority/DSCP banding, qdisc tracking, and statistics exported back through TC qdisc offload paths.

## Important APIs and Data Structures
`struct nfp_abm` is the app-level state: firmware capability fields (`red_support`, `num_prios`, `num_bands`, `action_mask`), threshold/action arrays, DSCP priority-map geometry, eswitch mode, and runtime symbols for queue levels and stats.

`struct nfp_abm_link` is the per-vNIC/port state: data vNIC, queue base/count, last stats refresh time, priority and DSCP maps, root qdisc pointer, and a radix tree of tracked qdiscs keyed by qdisc handle major.

`struct nfp_qdisc` models the TC qdisc hierarchy for offload decisions. It records type (`NONE`, `MQ`, `RED`, `GRED`), handles, use count, child array, parameter/offload state, and per-type statistics. RED/GRED state is per band with ECN flag, threshold, basic stats, previous stats, xstats, and previous xstats.

`struct nfp_alink_stats` and `struct nfp_alink_xstats` carry firmware queue counters into TC stats accounting.

Inline capability helpers (`nfp_abm_has_prio()`, `nfp_abm_has_drop()`, `nfp_abm_has_mark()`) centralize feature tests from firmware-reported fields.

The declared APIs split into qdisc setup/offload (`nfp_abm_setup_root()`, `nfp_abm_setup_tc_red()`, `nfp_abm_setup_tc_mq()`, `nfp_abm_setup_tc_gred()`), classifier block setup, firmware control reads/writes, priority-map update, queue-manager enable/disable, and stats reads.

## Control Flow
The header itself has no executable flow beyond simple feature helpers. Its structure implies the ABM lifecycle: app capability discovery fills `struct nfp_abm`; each link owns queue mapping and qdisc state; TC setup callbacks mutate tracked qdiscs; qdisc compilation programs firmware queue levels/actions; stats reads refresh `nfp_alink_stats` and report deltas.

## Dependencies
It depends on Linux TC/devlink infrastructure (`net/devlink.h`, `net/pkt_cls.h`, `net/pkt_sched.h`), kernel collections (`list_head`, radix tree), and local opaque types `struct nfp_app` and `struct nfp_net`. `MAX_DPs` and queue constants used by the RED band array and threshold math come from included networking/NFP context.

## Integration Points
`qdisc.c` consumes the qdisc structures and setup prototypes. ABM control code is expected to implement `nfp_abm_ctrl_*` functions for firmware symbols/registers. Classifier and priority mapping code use the link/app structures to connect TC filters, DSCP maps, and per-band queue behavior.

## Risks
The qdisc state is sensitive to TC handle lifetime, root/child use counts, and `NFP_QDISC_UNTRACKED` sentinel handling. Firmware capability fields gate whether RED/GRED parameters are legal; incorrect defaults could program unsupported drop/mark actions. Stats use previous snapshots, so backlog reset and refresh timing must remain consistent to avoid negative or duplicated deltas.

## Test/Build Signals
Build coverage comes from compiling the NFP driver with ABM enabled and verifying all declared functions are implemented by sibling ABM sources. Runtime signals include TC `mq`, `red`, and `gred` offload attach/destroy/stats operations, devlink eswitch mode interactions, and firmware stats/control read-write errors.
