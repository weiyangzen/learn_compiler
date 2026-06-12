# Research: sources/linux/drivers/net/ethernet/netronome/nfp/abm/ctrl.c

## Purpose
`abm/ctrl.c` is the firmware-control layer for the NFP ABM app. It discovers firmware runtime symbols, validates ABM capability parameters, writes queue thresholds/actions and DSCP priority maps, enables/disables queue management through mailbox commands, and reads per-queue statistics.

## Important APIs/Data Structures
Symbol name macros describe firmware ABI entries for priority counts, band counts, action masks, RED support, queue levels, queue-manager stats, and queue stats. `nfp_abm_ctrl_stat()` is the common runtime-symbol stat reader. `__nfp_abm_ctrl_set_q_lvl()` and `__nfp_abm_ctrl_set_q_act()` update firmware queue threshold/action slots and mirror state in `abm->thresholds` and `abm->actions`. `nfp_abm_ctrl_find_addrs()` fills core ABM capability and symbol pointers.

## Control Flow
Initialization calls `nfp_abm_ctrl_find_addrs()`, which determines PF ID, reads optional firmware ABI symbols for RED support, band/prio counts, and action mask, computes priority-map length and DSCP mask, validates that band/prio counts are sane powers of two, and locates queue-level and stats symbols when RED support is available. Per-link setup calls `nfp_abm_ctrl_read_params()` to read queue base and validate mailbox capacity. Runtime qdisc/classifier changes call threshold/action setters or `nfp_abm_ctrl_prio_map_update()`, which writes map payload into the vNIC mailbox and triggers `NFP_NET_CFG_MBOX_CMD_PCI_DSCP_PRIOMAP_SET`.

Stats readers compute queue IDs as `band * NFP_NET_MAX_RX_RINGS + queue_base + queue`, then read firmware runtime symbols or basic vNIC stats depending on whether priority support exists.

## Dependencies
The file depends on NFP CPP runtime symbol access, NFP firmware tables, NFP mailbox APIs, vNIC configuration accessors, `nfp_abi.h` mailbox command IDs, and ABM data structures from `main.h`. It uses kernel helpers for powers of two, bit masks, and overflow-aware array sizing.

## Integration Points
`abm/main.c` uses this file during ABM initialization, vNIC allocation/init, e-switch mode transitions, and ethtool stats. `abm/cls.c` uses `nfp_abm_ctrl_prio_map_update()` to install classifier-derived DSCP maps. ABM qdisc code uses queue-level/action/stat functions to offload RED/GRED behavior.

## Risks
Firmware ABI mismatch is the main risk: missing symbols, unexpected symbol sizes, invalid band/prio counts, or too-small vNIC mailboxes cause initialization or offload failure. Queue ID math depends on `queue_base`, `NFP_NET_MAX_RX_RINGS`, and band counts matching firmware layout. Cached threshold/action values avoid redundant writes but must stay consistent with firmware reset paths. Optional RED support means some features compile but return unsupported at runtime.

## Test/Build Signals
Build signals require the NFP core runtime-symbol, mailbox, and netdev configuration APIs. Runtime signals include successful ABM init with valid `num_bands`, `num_prios`, `prio_map_len`, and symbol pointers; successful queue-management enable/disable mailbox commands; successful DSCP map mailbox update; and nonzero/consistent RED queue stats through ethtool or qdisc diagnostics.
