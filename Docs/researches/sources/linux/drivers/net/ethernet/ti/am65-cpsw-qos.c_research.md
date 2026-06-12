# Research: sources/linux/drivers/net/ethernet/ti/am65-cpsw-qos.c

## Purpose
- Implements AM65 CPSW quality-of-service offloads for Linux traffic control and link-state handling.
- Covers `mqprio` queue/priority mapping and shapers, P0 TX queue rate limiting, taprio/EST gate schedules, IET MAC Merge preemption control, and limited flower policer offload for broadcast/multicast packet rates.

## Important APIs/Data Structures
- Public entry points are `am65_cpsw_qos_ndo_setup_tc()`, `am65_cpsw_qos_ndo_tx_p0_set_maxrate()`, `am65_cpsw_qos_tx_p0_rate_init()`, `am65_cpsw_qos_link_up()`, `am65_cpsw_qos_link_down()`, `am65_cpsw_iet_commit_preemptible_tcs()`, and `am65_cpsw_iet_common_enable()`.
- Uses `struct am65_cpsw_qos` subfields from `am65-cpsw-qos.h`: `est_admin`, `est_oper`, `mqprio`, `iet`, `ale_bc_ratelimit`, and `ale_mc_ratelimit`.
- `enum timer_act` describes whether an ESTF timer must be programmed, stopped first, or left running while only schedule RAM changes.
- `struct tc_mqprio_qopt_offload`, `struct tc_taprio_qopt_offload`, `struct flow_cls_offload`, and `struct flow_block_offload` are the main kernel TC objects consumed.

## Control Flow
- `am65_cpsw_qos_ndo_setup_tc()` dispatches by TC setup type to capability queries, taprio replacement/destruction, mqprio setup/reset, or flower block setup.
- `mqprio` setup validates shaper constraints, programs Linux TC queue mappings, writes the per-port TX priority map, applies per-priority CIR/EIR shapers, and updates IET preemptible traffic classes.
- IET common enable scans ports for RX IET enable, toggles the global CPSW IET bit, programs per-port verify timeout counts based on link speed and PHY mode, optionally waits for MAC Merge verification, and commits the preemptible TC mask.
- Taprio replace requires a running link, non-round-robin P0 RX priority mode, known speed, and no cycle-time extension. It copies the offload request, validates command RAM usage, selects an inactive EST buffer, writes fetch commands, adjusts past base times to a future cycle, enables port/common EST, starts CPTS ESTF if needed, and stores the schedule as admin state.
- EST state is promoted from admin to oper when hardware buffer selection indicates the transition completed.
- Flower policer setup supports only packet-rate policers matching broadcast destination or multicast-prefix destination, then programs ALE broadcast/multicast RX ratelimit state. Destroy clears matching cookies and disables the ALE rate limit.
- Link up/down updates cached speed, reapplies shapers, refreshes IET state, and purges taprio if the link was down too long.

## Dependencies
- Includes runtime PM, math/math64, time, units, and packet classifier APIs.
- Depends on `am65-cpsw-nuss.h` for common/port/netdev helpers and MMIO bases, `am65-cpsw-qos.h` for register constants and QoS state, `am65-cpts.h` for ESTF timers and PHC time, and `cpsw_ale.h` for ALE packet-rate policers.
- Assumes NUSS core manages `pf_p0_rx_ptype_rrobin`; taprio and P0 TX maxrate reject configurations that conflict with round-robin P0 receive priority behavior.

## Integration Points
- Installed as NUSS netdev `.ndo_setup_tc` and `.ndo_set_tx_maxrate`.
- Called by NUSS phylink MAC callbacks through `am65_cpsw_qos_link_up()` and `am65_cpsw_qos_link_down()`.
- Uses CPTS ESTF outputs as the periodic timer source for taprio/EST schedules.
- Uses ALE hardware policer hooks for flower offload and ALE MMIO state indirectly through the common ALE pointer.

## Risks
- `am65_cpsw_qos_tx_rate_calc()` divides by `bus_freq / 1000000`; invalid or unexpectedly low bus frequency would break rate programming.
- Taprio depends on accurate link speed and CPTS time. It rejects some future timer changes and requires stopping taprio first, which can surprise users.
- EST command RAM is finite and command count expands when intervals exceed `AM65_CPSW_FETCH_CNT_MAX`; schedule validation must catch oversized schedules.
- IET verification is polled and speed/interface dependent; unsupported PHY modes return errors and failed verification silently prevents preemptible-mask commit.
- Flower policer offload is intentionally narrow: unsupported dissector keys, source MAC matches, byte-rate policers, peak/average rates, or unsupported actions return `-EOPNOTSUPP`.
- `mqprio` and P0 queue rate limiting require high-to-low sequential masks; non-sequential user requests fail.

## Test/Build Signals
- Build requires `CONFIG_TI_AM65_CPSW_QOS` users to resolve NUSS, CPTS, classifier, and ALE symbols.
- Functional signals include successful `tc qdisc replace ... mqprio`, `taprio` schedule install/destroy, link-up shaper reapplication, IET verification and preemptible TC updates, `ndo_set_tx_maxrate` queue rate changes, and flower policer install/delete for broadcast and multicast packet-rate matches.
