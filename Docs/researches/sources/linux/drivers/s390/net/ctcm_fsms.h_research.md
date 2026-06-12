# Research: sources/linux/drivers/s390/net/ctcm_fsms.h

## Purpose

`ctcm_fsms.h` declares the state and event contract for the CTCM channel, CTC-MPC channel, CTCM device, and MPC group state machines. It is the shared header that lets `ctcm_main.c`, `ctcm_fsms.c`, and `ctcm_mpc.c` agree on event numbers, state numbers, transition tables, and selected non-static actions.

## Important APIs and Data Structures

The key enums are `enum ctc_ch_events`, `enum ctc_ch_states`, `enum dev_states`, `enum dev_events`, `enum mpcg_events`, and `enum mpcg_states`. Base CTC events include CCW return-code events, unit-check events, IRQ events, timers, and start/stop commands; MPC extends them with XID and sweep timer events. Base CTC states run from idle/stopped through setup, RX/TX, error, termination, and not-operational states; MPC extends them with XID negotiation states.

The header declares the name arrays, `ch_fsm`, `ctcmpc_ch_fsm`, `dev_fsm`, and their lengths. It also exposes `ctcm_ccw_check_rc()`, `ctcm_purge_skb_queue()`, `ctcm_chx_txidle()`, and `ctcmpc_chx_rxidle()`.

## Control Flow

This file does not implement control flow, but it defines the legal vocabulary used at runtime. IRQ handling in `ctcm_main.c` maps channel status and sense information into `CTC_EVENT_*` values, while FSM tables in `ctcm_fsms.c` map those events and current states to action functions. MPC group negotiation in `ctcm_mpc.c` uses `MPCG_EVENT_*` and `MPCG_STATE_*` to sequence XID0/XID7 negotiation and ready/inoperative transitions.

## Dependencies

The header includes kernel networking, timer, interrupt, s390 CCW/group, IDAL, and uaccess headers, then includes `fsm.h` and `ctcm_main.h`. This creates a tight compile-time relationship with both the generic FSM layer and CTCM channel/private structures.

## Integration Points

`ctcm_main.c` uses the channel state/event declarations when creating FSMs and translating IRQs. `ctcm_fsms.c` provides the tables and action implementations declared here. `ctcm_mpc.c` uses the MPC group state machine enums and exposed channel actions during XID negotiation, sweep handling, and discontact processing.

## Risks

The numeric layout matters because `CTC_EVENT_SEND_XID` starts at `CTC_NR_EVENTS`, and MPC channel states start at `CTC_NR_STATES`. Adding or reordering states/events without updating transition tables and name arrays can break the jump matrix or diagnostics. The header includes many implementation-heavy kernel headers, so dependency changes can ripple across all CTCM translation units.

## Test and Build Signals

Build failures in `init_fsm()` calls or missing name-array entries are the primary compile-time signals. Runtime validation is provided by FSM diagnostics naming correct states/events and by successful transitions through base CTC and MPC XID states without invalid-state logs from `fsm_event()`.
