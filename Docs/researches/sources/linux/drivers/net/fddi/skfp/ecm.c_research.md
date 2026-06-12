# Research: sources/linux/drivers/net/fddi/skfp/ecm.c

## Purpose
This file implements SMT Entity Coordination Management (ECM), the state machine that inserts or removes the station from the FDDI ring, coordinates trace propagation, performs simulated path tests, and controls the optical bypass when present.

## Important APIs/Data Structures
Public entry points are `ecm_init()` and `ecm()`. Local helpers are `ecm_fsm()`, `start_ecm_timer()`, `stop_ecm_timer()`, and `prop_actions()`. ECM state is stored in `smc->mib.fddiSMTECMState`; working variables live in `struct s_ecm` as `path_test`, `trace_prop`, `sb_flag`, `DisconnectFlag`, `ecm_line_state`, and `ecm_timer`.

The state machine uses `EC0_OUT`, `EC1_IN`, `EC2_TRACE`, `EC3_LEAVE`, `EC4_PATH_TEST`, `EC5_INSERT`, `EC6_CHECK`, and `EC7_DEINSERT`. Action phases are encoded by ORing the state with `AFLAG`.

## Control Flow
`ecm_init()` sets the initial state to action `EC0_OUT`, marks path test as passed, clears trace and stuck-bypass flags, and disables line-state polling. `ecm()` repeatedly calls `ecm_fsm()` with the incoming event and then a neutral event until the state stabilizes, then reports the result through `ecm_state_change()`.

In `EC0_OUT`, a connect event either moves directly to `EC1_IN` or, on DAS with bypass present, starts bypass insertion in `EC5_INSERT`. `EC1_IN` starts all present PCMs and sets MAC T-Req control; trace events move to `EC2_TRACE`, while disconnect moves to `EC3_LEAVE`. `EC2_TRACE` runs a Trace_Max timer and either propagates trace, leaves for path test, or records trace expiration. `EC3_LEAVE` stops PCMs and waits TD_min before going out, path-testing, or de-inserting bypass. `EC4_PATH_TEST` simulates path-test completion after a timer. `EC5_INSERT`, `EC6_CHECK`, and `EC7_DEINSERT` drive bypass hardware and poll line states for QLS/HLS or stuck bypass conditions.

## Dependencies
The file includes `h/types.h`, `h/fddi.h`, `h/smc.h`, and `h/smtstate.h`. It calls `queue_event()`, `smt_timer_start()`, `smt_timer_stop()`, `sm_pm_bypass_req()`, `sm_pm_bypass_present()`, `sm_pm_get_ls()`, `sm_ma_control()`, `cfm_get_mac_input()`, `cfm_get_mac_output()`, `pcm_get_s_port()`, `ecm_state_change()`, and event/status macros such as `RS_SET()` and `AIX_EVENT()`.

## Integration Points
SMT actions dispatch ECM connect, disconnect, trace, and timer events. PCM receives `PC_START`, `PC_STOP`, and `PC_TRACE` events from ECM. RMT and SRF observe ring status changes through `RS_SET()` and AIX event hooks. CFM supplies MAC input/output port information for trace propagation on DAS stations.

## Risks
Timer events and neutral poll events share the same state-machine path, so stale timer tokens must be prevented by the timer layer. Bypass check state repeatedly polls line state and depends on `smc->e.ecm_line_state` causing PCM to report QLS/HLS accurately. Trace propagation differs for concentrator and non-concentrator builds; only the compiled variant is exercised. Path test is simulated rather than implemented, so failure handling depends on external updates to `smc->e.path_test`.

## Test/Build Signals
Useful tests cover connect/disconnect without bypass, DAS bypass insert/deinsert, Trace_Max expiry, trace propagation from MAC and PHY entities, pending path-test transitions, stuck-bypass detection, remote disconnect notification, and timer cancellation on state exit. Build should cover both default non-concentrator and concentrator variants if those configs are supported.
