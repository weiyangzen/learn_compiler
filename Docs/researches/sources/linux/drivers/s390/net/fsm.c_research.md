# Research: sources/linux/drivers/s390/net/fsm.c

## Purpose

`fsm.c` implements a generic finite-state-machine helper used by CTCM and potentially other s390 networking code. It allocates FSM instances, builds jump matrices from state/event/action templates, manages FSM timers, exposes state-name lookup, and exports these helper symbols.

## Important APIs and Data Structures

Public APIs are `init_fsm()`, `kfree_fsm()`, `fsm_getstate_str()`, `fsm_settimer()`, `fsm_deltimer()`, `fsm_addtimer()`, and `fsm_modtimer()`. Optional debug-history functions are compiled only when `FSM_DEBUG_HISTORY` is enabled.

The implementation uses `fsm_instance`, `fsm`, `fsm_node`, and `fsm_timer` from `fsm.h`. The jump matrix is indexed as `nr_states * event + state`, so each event/state pair maps directly to an action function pointer.

## Control Flow

`init_fsm()` allocates an instance, an `fsm` descriptor, and a zeroed jump matrix, then validates every template entry before storing the action. `kfree_fsm()` releases the jump matrix, descriptor, and instance. `fsm_getstate_str()` reads the atomic state and returns a name or `"Invalid"`.

Timer helpers wrap `struct timer_list`. `fsm_settimer()` initializes a timer object for an FSM, `fsm_addtimer()` configures expiry event/argument and starts the timer, `fsm_deltimer()` deletes it, and `fsm_modtimer()` restarts it. Timer expiry calls `fsm_event()` on the owning FSM with the configured event and argument.

## Dependencies

The file depends on `fsm.h` plus Linux module, export, slab, and timer APIs. Consumers must provide valid state/event name arrays, template entries, and stable event arguments for timer callbacks.

## Integration Points

`ctcm_main.c`, `ctcm_fsms.c`, and `ctcm_mpc.c` use this helper for channel, device, and MPC group state machines. Timers created here drive retry, restart, XID timeout, and sweep behavior in the CTCM/MPC code.

## Risks

The helper does not serialize FSM event dispatch; callers must handle concurrency around IRQ, timer, tasklet, and process context. `fsm_addtimer()` calls `timer_setup()` each time before `add_timer()`, so callers must avoid adding an already active timer. Template index validation catches out-of-range states/events at initialization, but duplicate table entries overwrite earlier actions silently.

## Test and Build Signals

Build signals include exported symbol resolution for FSM consumers. Runtime signals include no invalid-state/event logs, expected state-name output through sysfs/debug, timer expiry delivering the configured event, and clean module unload after deleting timers and freeing FSM instances.
