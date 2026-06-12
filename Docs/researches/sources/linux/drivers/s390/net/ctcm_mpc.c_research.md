# Research: sources/linux/drivers/s390/net/ctcm_mpc.c

## Purpose

`ctcm_mpc.c` implements the MPC extension for the CTCM driver. It provides the exported MPC channel allocation/connectivity/flow-control API, the MPC group FSM, XID0/XID7 negotiation, TH/PDU receive unpacking, sweep and discontact handling, and MPC-specific bottom-half processing.

## Important APIs and Data Structures

Exported APIs are `ctc_mpc_alloc_channel()`, `ctc_mpc_establish_connectivity()`, `ctc_mpc_dealloc_ch()`, and `ctc_mpc_flow_control()`. Internal but cross-file helpers include `ctcmpc_bh()`, `ctcmpc_init_mpc_group()`, `mpc_group_ready()`, `mpc_channel_action()`, `mpc_action_discontact()`, and `mpc_action_send_discontact()`.

The file uses protocol data structures from `ctcm_mpc.h`: `struct xid2`, `struct th_header`, `struct th_sweep`, `struct pdu`, `struct qllc`, `struct mpcg_info`, and `struct mpc_group`. It also defines the MPC group FSM table `mpcg_fsm`, state/event names, initial XID data, and standard TH templates.

## Control Flow

Passive open through `ctc_mpc_alloc_channel()` stores a callback, opens the netdev if needed, starts channel bring-up, and waits for XID negotiation. Active open through `ctc_mpc_establish_connectivity()` moves from passive XID wait into active XID0 I/O when both channel FSMs are ready. `mpc_channel_action()` tracks read/write channel membership and starts group-level XID negotiation once the minimum channel set is active.

XID processing uses the MPC group FSM. `mpc_action_doxid0()` and `mpc_action_doxid7()` prepare channel CCWs and trigger side-specific I/O. `mpc_action_rcvd_xid0()` and `mpc_action_rcvd_xid7()` count outstanding XIDs, validate partner XIDs, advance group states, and eventually schedule `mpc_group_ready()`. Ready state starts read I/O, puts write idle, clears busy, and invokes pending callbacks.

Receive bottom-half processing dequeues SKBs and calls `ctcmpc_unpack_skb()`. That function distinguishes normal TH/PDU data, sweep request/response, XID control frames, and discontact frames. Data PDUs are copied into fresh SKBs with SNA/SNAP protocol tagging and delivered via `netif_rx()`.

## Dependencies

This file depends on `ctcm_main.h`, `ctcm_mpc.h`, `ctcm_fsms.h`, the generic FSM helper, Linux networking/SKB APIs, tasklets, timers, s390 CCW APIs, and the CTCM debug macros. It expects `ctcm_main.c` to allocate channels with MPC CCW slots, tasklets, timers, and group private data before these actions run.

## Integration Points

`ctcm_main.c` calls `ctcmpc_init_mpc_group()`, schedules `ctcmpc_bh()` through channel tasklets, and uses MPC transmit helpers indirectly through the netdev ops. `ctcm_fsms.c` invokes MPC helpers from channel/device state transitions and emits MPC group events during XID and channel up/down changes. External SNA/MPC users use the exported `ctc_mpc_*` functions to allocate, connect, disconnect, and apply flow control to a port.

## Risks

MPC negotiation is stateful and timing-sensitive; race conditions among IRQs, timers, tasklets, and external callbacks can leave outstanding XID counters inconsistent. The receive path queues out-of-sequence frames and declares group INOP after repeated ordering failures, so sequence-number handling changes can cause data loss. Several callbacks are retried and then force INOP, requiring care to avoid callback reuse after state teardown. SKB data pointer rewrites during XID setup and unpacking are another high-risk area.

## Test and Build Signals

Build signals include successful export resolution for `ctc_mpc_*` and cross-file helpers. Runtime signals include successful passive and active XID0/XID7 negotiation, callback invocation with a valid `group_max_buflen`, transition to `MPCG_STATE_READY`, correct delivery of SNA/SNAP PDUs, successful flow-control on/off transitions, and clean discontact/deallocation paths.
