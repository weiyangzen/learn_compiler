# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb/sge.h

## Purpose

`sge.h` declares the Scatter Gather Engine interface for the Chelsio T1/T2 `cxgb` Ethernet driver. It is the public contract between adapter setup, interrupt handling, NAPI polling, transmit entry points, VLAN feature toggling, scheduler tuning, and SGE statistics collection.

## Important APIs/data structures

`struct sge_intr_counts` records interrupt and queue fault counters, including RX allocation drops, pure responses, unhandled interrupts, response queue empty/overflow events, freelist empty events, packet size errors, packet mismatch events, and per-command-queue full/restart counts.

`struct sge_port_stats` records per-port offload-visible counters: RX checksum successes, TX checksum offloads, TSO requests, VLAN extraction/insertion, and TX buffers that needed more header room.

The main lifecycle APIs are `t1_sge_create`, `t1_sge_configure`, `t1_sge_set_coalesce_params`, and `t1_sge_destroy`. Runtime APIs include `t1_sge_start`, `t1_sge_stop`, interrupt enable/disable/clear/error handling, `t1_interrupt`, `t1_interrupt_thread`, `t1_poll`, `t1_start_xmit`, `t1_vlan_mode`, `t1_sge_get_intr_counts`, `t1_sge_get_port_stats`, and `t1_sched_update_parms`.

## Control flow

This header has no executable control flow. The declared flow is: adapter software setup creates and configures an SGE instance, adapter hardware initialization starts it, networking sends packets through `t1_start_xmit`, receive/response work is serviced through `t1_interrupt` and `t1_poll`, and slow/fatal SGE errors are routed through `t1_sge_intr_error_handler` and the threaded interrupt path.

## Dependencies

The header depends on Linux types, interrupt definitions, byte-order support, `struct napi_struct`, `struct sk_buff`, `struct net_device`, `netdev_tx_t`, and `netdev_features_t`. It forward declares `struct adapter`, `struct sge_params`, and `struct sge`, so users can depend on the SGE API without seeing the private implementation.

## Integration points

`subr.c` uses the lifecycle and interrupt APIs while bringing up and tearing down adapter modules. The network device transmit path integrates through `t1_start_xmit`; NAPI integrates through `t1_poll`; VLAN acceleration settings integrate through `t1_vlan_mode`; diagnostics integrate through the two stats getters.

## Risks

The declarations expose many cross-module control points but keep `struct sge` opaque, so correctness depends on all callers honoring lifecycle ordering. Interrupt APIs are split across fast, slow, and threaded paths, which raises the risk of enabling interrupts before queues are configured or leaving stale causes uncleared during error recovery. The command queue arrays have fixed size 3, so implementations and diagnostics must keep the queue count aligned.

## Test/build signals

Build coverage comes from compiling the `cxgb` driver objects that include this header. Useful validation signals are successful compilation with the networking and NAPI types visible, link-time resolution of every `t1_sge_*` symbol, RX/TX traffic tests, VLAN offload toggles, interrupt storm/error injection tests, and ethtool or driver diagnostics showing sane `sge_intr_counts` and `sge_port_stats` values.
