# Research: sources/linux/drivers/s390/net/fsm.h

## Purpose

`fsm.h` defines the generic FSM interface, types, inline event dispatcher, inline state mutators, and timer API declarations. It is the contract used by CTCM channel/device/group logic to represent state machines without embedding switch statements everywhere.

## Important APIs and Data Structures

Key types are `fsm_function_t`, `fsm`, `fsm_instance`, `fsm_node`, and `fsm_timer`. `fsm_instance` stores the FSM descriptor, atomic current state, name, user data fields, wait queue, and optional debug history. `fsm_node` describes one state/event/action mapping. `fsm_timer` links a timer to an FSM instance and expiry event.

Important inline APIs are `fsm_event()`, `fsm_newstate()`, and `fsm_getstate()`. External APIs declared here include allocation/free, timer helpers, state-name lookup, and optional history functions.

## Control Flow

`fsm_event()` reads the current state, validates state and event ranges, looks up the action in the jump matrix, optionally records debug history, and invokes the action with the FSM instance, event, and caller-provided argument. `fsm_newstate()` atomically writes a new state and wakes waiters on the instance wait queue. `fsm_getstate()` returns the current atomic state.

## Dependencies

The header depends on kernel core, timer, time, slab, scheduler, string, and atomic APIs. The implementation is provided by `fsm.c`; consumers supply state/event arrays and templates.

## Integration Points

CTCM uses this header in `ctcm_main.h`, `ctcm_fsms.h`, and `ctcm_mpc.h`. Channel IRQ handlers and timer callbacks dispatch into FSM instances, while sysfs statistics use `fsm_getstate_str()` for human-readable state output.

## Risks

`fsm_event()` trusts the jump matrix and invokes action functions without locking, so caller-side synchronization is critical. The dispatcher treats missing actions as a nonzero return but does not change state, which can strand a device if a needed state/event combination is absent. The state name arrays are used for diagnostics; mismatched enum ordering produces misleading logs even if transitions still compile.

## Test and Build Signals

Compile-time signals include successful inclusion by consumers and correct prototypes. Runtime signals include valid action dispatch, correct wait-queue wakeup after `fsm_newstate()`, clear diagnostics for invalid state/event combinations, and no timer events delivered after consumers call `fsm_deltimer()`.
