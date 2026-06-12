# Research: sources/linux/drivers/net/ethernet/microsoft/mana/mana_bpf.c

## Purpose
This file implements MANA BPF/XDP integration. It runs attached XDP programs on receive buffers, supports XDP redirect/accounting, transmits XDP frames through the existing SKB transmit path, and handles `ndo_bpf` program attach/detach.

## Important APIs/data structures
External entry points include `mana_xdp_tx`, `mana_xdp_xmit`, `mana_run_xdp`, `mana_xdp_get`, `mana_chn_setxdp`, and `mana_bpf`. Internal helper `mana_xdp_set` performs program replacement and RX queue reconfiguration.

Important structures include `struct net_device`, `struct mana_port_context`, `struct mana_rxq`, `struct mana_stats_rx`, `struct mana_stats_tx`, `struct bpf_prog`, `struct xdp_buff`, `struct xdp_frame`, and `struct netdev_bpf`.

## Control flow
`mana_run_xdp` enters an RCU read section, gets the RX queue BPF program, initializes an XDP buffer over the packet data, runs the program, and handles actions. `XDP_PASS`, `XDP_TX`, and `XDP_DROP` are returned to the caller. `XDP_REDIRECT` calls `xdp_do_redirect`, records redirect stats on success, and marks the RX queue for flush. Aborted or invalid actions are reported through tracing or BPF warnings.

`mana_xdp_xmit` is the multi-frame XDP transmit path. It refuses work when the port is down, selects a TX queue from the current CPU, converts each `xdp_frame` into an SKB, pushes the Ethernet header back, locks the selected TX queue, calls `mana_start_xmit`, and updates XDP transmit stats for frames accepted before the first conversion/transmit failure.

`mana_xdp_set` updates the port's active program under RTNL. It rejects attaching a program when MTU exceeds `MANA_XDP_MTU_MAX`. If the port is up, it preallocates RX buffers, detaches the device, reattaches it so RX queue buffer mode matches XDP state, publishes the program to all RX queues with RCU assignment, and drops old program references. It also adjusts `ndev->max_mtu` based on whether XDP is active.

## Dependencies
The file depends on Linux BPF/XDP helpers, SKB and Ethernet helpers, RCU BPF program pointer rules, netlink extack reporting, per-queue u64 stats synchronization, and MANA Ethernet routines such as `mana_start_xmit`, `mana_pre_alloc_rxbufs`, `mana_detach`, `mana_attach`, and RX buffer cleanup.

## Integration points
`mana_bpf` is the netdev BPF command dispatcher and currently supports `XDP_SETUP_PROG`. RX data path code calls `mana_run_xdp`; XDP core calls `mana_xdp_xmit` for ndo XDP transmit; channel setup uses `mana_chn_setxdp` to publish the active program to RX queues. The file integrates with GDMA indirectly through the port context's adapter and queue structures.

## Risks
Attach/detach reconfiguration can fail after `apc->bpf_prog` has been updated; the error path restores the old pointer and deallocates preallocated buffers, but callers must observe the returned error. Program reference counts are per RX queue in `mana_chn_setxdp`, so queue count changes must stay synchronized with refcount adjustments. XDP frame transmit goes through SKB conversion, so allocation failure limits throughput and must stop the batch cleanly. MTU limits are mandatory for XDP buffer layout.

## Test/build signals
Build signals include successful compilation with BPF and XDP headers and linkage with MANA Ethernet functions. Runtime signals include successful `XDP_SETUP_PROG`, rejection of too-large MTU with extack, RX action handling for pass/drop/tx/redirect/aborted cases, correct redirect stats and flush behavior, successful XDP frame transmission accounting, and clean program detach restoring `max_mtu`.
