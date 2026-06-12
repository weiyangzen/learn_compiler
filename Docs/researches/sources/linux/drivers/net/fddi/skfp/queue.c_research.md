# Research: sources/linux/drivers/net/fddi/skfp/queue.c

## Purpose

`queue.c` implements the SMT event queue. It is the small dispatcher that decouples hardware interrupts, timers, and management requests from the ECM, CFM, RMT, SMT, and PCM state machines.

## Important APIs/Data Structures

The public functions are:

- `ev_init(struct s_smc *smc)`: initializes queue get/put pointers.
- `queue_event(struct s_smc *smc, int class, int event)`: appends an event to the circular event queue.
- `timer_event(struct s_smc *smc, u_long token)`: decodes a timer token and queues the corresponding event.
- `ev_dispatcher(struct s_smc *smc)`: drains queued events and calls the target state machine.
- `smt_online(struct s_smc *smc, int on)`: queues ECM connect or disconnect, dispatches immediately, and returns the current CF state.
- `do_smt_flag()` exists only in concentrator/debug builds to update debug verbosity flags.

The queue storage is `smc->q.ev_queue`, with pointer cursors `smc->q.ev_put` and `smc->q.ev_get`. Each entry has a `class` and `event`.

## Control Flow

`ev_init()` sets both cursors to the start of the queue.

`queue_event()` writes the event at `ev_put`, advances with wraparound at `MAX_EVENT`, and logs `SMT_E0137` if the put pointer catches the get pointer, indicating overflow.

`timer_event()` is called by the timer package with an encoded token. It extracts `EV_T_CLASS(token)` and `EV_T_EVENT(token)` and delegates to `queue_event()`.

`ev_dispatcher()` walks from `ev_get` to `ev_put`. For each event it dispatches by class:

- `EVENT_ECM` to `ecm()`.
- `EVENT_CFM` to `cfm()`.
- `EVENT_RMT` to `rmt()`.
- `EVENT_SMT` to `smt_event()`.
- `EVENT_PCMA` through `EVENT_PCMA + NUMPHYS - 1` to `pcm()`.

After each event, it advances and updates `smc->q.ev_get`, which lets `queue_event()` detect overruns while dispatch is active.

`smt_online()` is a synchronous convenience API around the same queue: it queues `EC_CONNECT` or `EC_DISCONNECT`, dispatches, and returns `fddiSMTCF_State`.

## Dependencies

The file includes `h/types.h`, `h/fddi.h`, and `h/smc.h`. It depends on state-machine entry points and event constants declared through those headers:

- `ecm()`, `cfm()`, `rmt()`, `smt_event()`, and `pcm()`.
- `EVENT_ECM`, `EVENT_CFM`, `EVENT_RMT`, `EVENT_SMT`, `EVENT_PCMA`, `MAX_EVENT`, `EC_CONNECT`, and `EC_DISCONNECT`.
- `EV_T_CLASS`, `EV_T_EVENT`, and timer token encoding shared with timer code.

## Integration Points

This is the integration hub for this work item:

- `hwt.c` and the timer package eventually call `timer_event()`.
- `hwmtm.c` calls `ev_dispatcher()` from the ISR after hardware interrupt processing.
- `rmt.c` and `pcmplc.c` queue follow-up ECM/CFM/PCM events.
- `pmf.c` queues RMT and ECM events when SET requests change operational state.

The queue makes recursive event generation manageable: state machines can queue more events while the dispatcher advances `ev_get`.

## Risks

Overflow handling only logs an error after `ev_put` catches `ev_get`; it does not drop cleanly or resize the queue. A burst of interrupt/timer/state-machine events can overwrite pending events if producers outpace dispatch.

The dispatcher treats unknown classes in the PCM range as PCM events and panics for anything else. Incorrect event class encoding can therefore trigger `SMT_E0121`.

There is no explicit locking in this file. Correctness depends on callers using it in contexts where SMT event queue access is serialized, typically with adapter interrupts disabled or driver locks held.

## Test/Build Signals

Build signals include successful linkage against all state-machine entry points for the active configuration and no missing event constants.

Runtime tests should cover queue wraparound, timer token dispatch, PCM event class ranges for each PHY, synchronous `smt_online()` connect/disconnect, and event generation from inside dispatched state machines.
