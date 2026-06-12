# Research: sources/linux/include/net/codel_impl.h

## Purpose
`codel_impl.h` implements the generic CoDel dequeue/drop/mark algorithm on top of the types and callbacks from `codel.h`.

## Important APIs/data structures
Important functions are `codel_params_init`, `codel_vars_init`, `codel_stats_init`, `codel_Newton_step`, `codel_control_law`, `codel_should_drop`, and `codel_dequeue`. It uses `struct codel_params`, `struct codel_vars`, `struct codel_stats`, and callback typedefs from `codel.h`.

## Control flow
`codel_dequeue` pulls an skb through the supplied dequeue callback, computes sojourn delay, decides whether delay has remained above target for the interval, enters or exits dropping state, schedules future drops using the control law, and either drops packets or marks ECN/CE when configured. A final CE threshold path can mark packets independently based on delay and optional DS-field selector/mask.

## Dependencies
It depends on `net/inet_ecn.h`, CoDel types, skb DS-field extraction, `WRITE_ONCE`, reciprocal scaling, and queue-specific callbacks supplied by callers.

## Integration points
Qdisc implementations include this header to instantiate the CoDel algorithm while providing queue length, enqueue timestamp, drop, and dequeue behavior.

## Risks
The algorithm relies on precise state transitions in `vars->dropping`, `first_above_time`, `drop_next`, and reciprocal square-root approximation. Incorrect backlog accounting or callback behavior can lead to excessive drops, no drops, or bad ECN marking. The DS-field CE threshold selector path depends on `skb_get_dsfield` returning valid values.

## Test/build signals
Build signals come from CoDel qdisc users. Behavioral tests should observe target/interval drop timing, ECN vs drop behavior, CE threshold marking, empty queue reset, and high-backlog while-loop behavior.
