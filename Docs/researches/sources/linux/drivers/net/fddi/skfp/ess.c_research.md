# Research: sources/linux/drivers/net/fddi/skfp/ess.c

## Purpose
This file implements End Station Support (ESS) for FDDI Synchronous Bandwidth Allocation (SBA). It processes Resource Allocation Frames (RAF), requests or changes synchronous bandwidth allocation, updates MIB SBA payload/overhead values, configures synchronous transmit bandwidth in FORMAC, and sends RAF replies or allocation requests.

## Important APIs/Data Structures
Public APIs are `ess_raf_received_pack()`, `ess_timer_poll()`, and `ess_para_change()`. Local helpers are `process_bw_alloc()`, `ess_send_response()`, `ess_send_alc_req()`, `ess_send_frame()`, and `ess_config_fifo()`.

The code uses SMT parameter structures from `smt.h` and parameter IDs from `smt_p.h`, especially P0015/P0016 resource command fields and P320B/P320F/P3210 path payload/overhead fields. Runtime state lives in `smc->ess` (`sync_bw_available`, `local_sba_active`, `raf_act_timer_poll`, `timer_count`, `sba_reply_pend`, `sync_bw`, `alloc_trans_id`) and in MIB fields such as `fddiESSPayload`, `fddiESSOverhead`, `fddiESSSynchTxMode`, and `mib.a[PATH0].fddiPATHSbaPayload`.

## Control Flow
`ess_raf_received_pack()` validates RAF parameters, determines whether the frame is local from `L_INDICATOR`, and dispatches by SBA command. Allocation requests from a local frame are rewritten with current payload/overhead and either looped to a local SBA or copied to a new SMT buffer for transmission. Allocation responses must match primary ring, sync bandwidth resource, success reason, and the saved transaction ID before `process_bw_alloc()` applies the returned payload/overhead.

Change requests are accepted only as SMT requests with valid parameters and primary-ring sync bandwidth. If the requested allocation can be processed, `ess_send_response()` replies with current allocation values. Report requests produce report replies. `ess_timer_poll()` periodically calls `ess_send_alc_req()` while allocation action polling is active; allocation requests carry deltas from current to desired static ESS MIB values.

`process_bw_alloc()` bounds payload and overhead, computes synchronous bandwidth from T-Neg, updates path SBA MIB values, calls `ess_config_fifo()`, and programs FORMAC TSYNC.

## Dependencies
The implementation is compiled only when `!SLIM_SMT` and `ESS` are enabled. It depends on `h/types.h`, `h/fddi.h`, `h/smc.h`, `h/smt_p.h`, `h/sba.h`, and `h/sba_def.h`. It calls SMT buffer/frame helpers (`smt_build_frame()`, `smt_get_mbuf()`, `smt_send_frame()`, `smt_free_mbuf()`, `smt_check_para()`, `sm_to_para()`, `smt_get_tid()`), plus hardware hooks `set_formac_tsync()` and `formac_reinit_tx()`.

## Integration Points
SMT receive processing passes RAF frames into `ess_raf_received_pack()`. Timer polling calls `ess_timer_poll()` to retry allocation changes. MIB or parameter changes can call `ess_para_change()` to reapply allocation settings. FORMAC FIFO layout and TSYNC programming are coordinated with `fplustm.c`.

## Risks
Several `sm_to_para()` results are used without null checks after earlier list validation; malformed frames outside the expected validation path can still be dangerous. Payload and overhead validation is minimal (`MAX_PAYLOAD` and overhead over 5000), and sync bandwidth arithmetic depends on signed negative FDDI timer values. Local SBA reply buffering can drop a frame if `sba_reply_pend` is already occupied. FIFO reinitialization is triggered from allocation changes and must not race active transmit handling.

## Test/Build Signals
Build with `ESS` enabled and `SLIM_SMT` disabled. Runtime tests should cover allocation request forwarding, local SBA pending replies, allocation response transaction mismatch, invalid parameter rejection, change/report request replies, static allocation retries from `ess_timer_poll()`, payload zero deallocation, payload/overhead bounds, TSYNC updates, and FIFO reinitialization when synchronous traffic becomes active.
