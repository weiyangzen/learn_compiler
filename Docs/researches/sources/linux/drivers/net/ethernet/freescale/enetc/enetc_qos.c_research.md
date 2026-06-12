# Research: sources/linux/drivers/net/ethernet/freescale/enetc/enetc_qos.c

## Purpose
This file implements ENETC traffic-control and time-sensitive networking offloads. It supports taprio/Qbv gate schedules, CBS credit-based shaping, ETF/TXTIME, PSFP/Qci stream identification/filtering/gating/metering, TC block callbacks, PSFP enable/disable, and TC capability queries.

## Important APIs and Data Structures
- `enetc_setup_tc_taprio()`, `enetc_setup_tc_cbs()`, `enetc_setup_tc_txtime()`, `enetc_setup_tc_psfp()`, and `enetc_qos_query_caps()` are the main TC entry points.
- `enetc_sched_speed_set()` updates hardware port speed for scheduler calculations.
- PSFP uses `struct enetc_streamid`, `struct enetc_psfp_filter`, `struct enetc_psfp_gate`, `struct enetc_psfp_meter`, `struct enetc_stream_filter`, and global `struct enetc_psfp epsfp`.
- Hardware programming uses command descriptor classes for port GCL, stream identity, stream filter, stream gate/GCL, and flow meter.
- `enetc_block_cb_list` tracks TC block callback binding.

## Control Flow
Taprio replacement first configures mqprio, then programs a gate control list through a command descriptor with DMA-backed GCL data, enables time gating, applies per-TC max SDU, and marks Qbv active. Destroy disables gating and resets mqprio/stat state.

CBS validates that only the top two traffic classes are shaped, enforces enable/disable ordering, checks idle/sendslope math, computes bandwidth and hiCredit, and writes CBS registers. ETF toggles per-TC time-specific departure but refuses to coexist with Qbv.

PSFP cls_flower setup validates actions and keys, parses MAC/VLAN/gate/police attributes, allocates or reuses stream filter/gate/meter objects, programs hardware in sequence, and records software state under `epsfp.psfp_lock`. Destroy disables stream identity and unreferences the chain. Stats query reads stream-filter counters and reports deltas.

TC block binding registers `enetc_setup_tc_block_cb()` and tracks active ports in `epsfp.dev_bitmap`; global PSFP resources are cleaned when no ports remain.

## Dependencies
- Depends on ENETC command ring helpers, hardware descriptor structs from `enetc_hw.h`, core netdevice private state, mqprio helpers, and PSFP hardware capability fields.
- Uses Linux TC offload, flow dissector/action, pkt_sched, refcount, bitmap, and spinlock APIs.
- Legacy PF `ndo_setup_tc` routes TC setup calls here.

## Integration Points
- PF netdevice setup exposes `NETIF_F_HW_TC` only when PSFP enable succeeds.
- Phylink link-up code calls `enetc_sched_speed_set()` for Qbv and MAC Merge code can interact with pause behavior.
- Ettool stats report taprio window drops and MAC Merge state from related fields.
- Command descriptors share `enetc_send_cmd()` with ethtool flow steering and other PF configuration.

## Risks
- PSFP state is global (`epsfp`) rather than per device; multi-port concurrency and cleanup ordering require care.
- Several PSFP list lookups happen outside the spinlock before later locked updates, which is sensitive to TC callback serialization assumptions.
- Hardware resource indexes come from chain/action `hw_index` values and capability limits; bad userspace inputs must be rejected consistently.
- Taprio and ETF are mutually exclusive in hardware; missed checks could corrupt scheduling.
- CBS arithmetic depends on current `priv->speed`; stale speed can misprogram shaping.
- `clean_psfp_all()` frees software lists but does not itself walk hardware disable operations for every object.

## Test and Build Signals
- Build should cover TC, flower, gate, police, and refcount APIs.
- Runtime tests should cover taprio replace/destroy/stats, CBS enable/disable ordering and invalid slopes, ETF enable with/without Qbv, PSFP bind/unbind, cls_flower replace/destroy/stats with MAC/VLAN/gate/police combinations, resource exhaustion, and multi-port cleanup.
- Hardware tests should verify actual gate timing, CBS bandwidth, TXT time departure, and PSFP counter deltas.
