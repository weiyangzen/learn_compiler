# Research: sources/linux/drivers/net/fddi/skfp/rmt.c

## Purpose

`rmt.c` implements SMT Ring Management. It tracks whether the MAC is isolated, non-operational, ring-operational, detecting duplicate addresses, handling duplicate-address states, sending directed beacons, or tracing. It reacts to MAC/ring events, timers, and configuration flags by controlling MAC mode, notifying SMT, and queuing ECM reconnect/disconnect or trace events.

## Important APIs/Data Structures

Public functions are:

- `rmt_init(struct s_smc *smc)`: initializes RMT state and flags.
- `rmt(struct s_smc *smc, int event)`: dispatcher entry point that runs the RMT FSM to stability.

Static helpers include:

- `rmt_fsm()` for state/event handling.
- `rmt_dup_actions()`, `rmt_reinsert_actions()`, `rmt_leave_actions()`, and `rmt_new_dup_actions()` for duplicate-address policy.
- `start_rmt_timer0()`, `start_rmt_timer1()`, `start_rmt_timer2()` and matching stop helpers for SMT timer integration.

The state constants are `RM0_ISOLATED`, `RM1_NON_OP`, `RM2_RING_OP`, `RM3_DETECT`, `RM4_NON_OP_DUP`, `RM5_RING_OP_DUP`, `RM6_DIRECTED`, and `RM7_TRACE`. State is stored in `smc->mib.m[MAC0].fddiMACRMTState`, with `AFLAG` marking action-entry execution.

Important flags include `smc->r.rm_join`, `rm_loop`, `dup_addr_test`, `da_flag`, `bn_flag`, `jm_flag`, `no_flag`, `sm_ma_avail`, `loop_avail`, and timer expiration flags.

## Control Flow

`rmt_init()` starts in `ACTIONS(RM0_ISOLATED)`, clears duplicate address and beacon flags, marks no ring operational, and disables MAC unitdata availability.

`rmt()` repeatedly calls `rmt_fsm()` with the original event once, then event zero until no state changes occur. It then calls `rmt_state_change()`.

`rmt_fsm()` begins with a global transition: if neither join nor loop is allowed and the state is not isolated, it reports no ring operation, indicates ring down, and moves to isolated.

State actions perform entry work:

- `RM0_ISOLATED` stops timers, sets MAC offline, clears availability, and marks no ring.
- `RM1_NON_OP` starts the non-operational timer, sets MAC beacon mode, reports ring down, and indicates no ring operation.
- `RM2_RING_OP` stops timers, marks MAC/unitdata/loop availability, clears no-ring status, indicates ring up, and updates counters.
- `RM3_DETECT` starts duplicate-address detection timers and polls beacon/claim status.
- `RM4_NON_OP_DUP` starts announce/stuck/poll timers and continues duplicate-address handling.
- `RM6_DIRECTED` sends directed beacons and eventually escalates to trace.
- `RM7_TRACE` queues ECM trace propagation.

Event transitions react to ring up/down, claim/beacon detection, TRT expiration, duplicate address test results, poll timers, and directed beacon timers.

## Dependencies

The file includes `h/types.h`, `h/fddi.h`, `h/smc.h`, and `h/smtstate.h`. It depends on:

- `queue_event()`, `smt_timer_start()`, and `smt_timer_stop()` for event/timer integration.
- MAC control helpers `sm_ma_control()`, `sm_mac_check_beacon_claim()`, `sm_mac_get_tx_state()`, and, for non-Supernet III, `restart_trt_for_dbcn()`.
- SMT reporting helpers `rmt_indication()`, `rmt_state_change()`, `smt_stat_counter()`, `RS_SET()`, `RS_CLEAR()`, and `SMT_ERR_LOG()`.

## Integration Points

RMT events are dispatched by `queue.c` under `EVENT_RMT`. MAC and FORMAC interrupt handlers outside this file queue events such as `RM_RING_OP`, `RM_RING_NON_OP`, beacon/claim observations, and TRT expiration. PMF can queue `RM_ENABLE_FLAG` when `fddiMACMA_UnitdataEnable` changes.

RMT controls the MAC through `sm_ma_control()` with modes such as `MA_OFFLINE`, `MA_RESET`, `MA_BEACON`, and `MA_DIRECTED`. It interacts with ECM by queuing `EC_DISCONNECT`, `EC_CONNECT`, and `EC_TRACE_PROP`.

## Risks

Duplicate address behavior is policy-sensitive. If `rmt_dup_mac_behavior` is set, the driver reconnects after duplicate detection even though comments note this may not conform to the SMT specification. If unset, the station leaves the ring.

Timer sequencing is central to correct ring behavior. `mac_d_max`, `rmt_t_stuck`, `rmt_t_poll`, `rmt_t_announce`, and `rmt_t_direct` all drive different transitions; incorrect values can cause premature trace or failure to detect stuck beacons.

The FSM uses action states encoded in the same MIB field as stable states. Consumers must mask `AFLAG` when interpreting the state.

For non-Supernet III, directed beacon handling periodically calls `restart_trt_for_dbcn()` to work around chipset behavior; removing that path can break older hardware.

## Test/Build Signals

Build signals include successful compilation with and without `SUPERNET_3` and linkage to MAC/SMT helpers.

Runtime validation should cover connect from isolated to non-op, ring-up and ring-down transitions, duplicate-address pass/fail flows, directed beacon to trace escalation, PMF unitdata enable changes, reconnect policy behavior, and timer poll behavior during stuck beacon detection.
