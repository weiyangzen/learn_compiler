# Research: sources/linux/kernel/trace/rv/rv_reactors.c

## Purpose
Implements the RV reactor registry and tracefs controls that select how monitors react to model exceptions.

## Important APIs/Data Structures
- `rv_register_reactor()` and `rv_unregister_reactor()` manage reactor registration.
- `reactor_populate_monitor()` creates each monitor's `reactors` file and assigns the default `nop` reactor.
- `init_rv_reactors()` creates `available_reactors` and `reacting_on`, registers the built-in `nop` reactor, and enables reactions.
- `rv_react()` invokes the selected monitor reactor when reacting is globally enabled.

## Control Flow
- The available-reactors seq file lists registered reactor names under `rv_interface_lock`.
- A monitor's `reactors` file marks the selected reactor in brackets and accepts a reactor name to switch callbacks.
- Switching a reactor disables an enabled monitor, updates `mon->reactor` and `mon->react`, then re-enables it; containers propagate the selection to immediate children.
- `reacting_on` is a global boolean guarded with barriers and tracepoint synchronization after writes.
- `rv_react()` uses a wait override map around the callback so reactors can run from monitor contexts without lockdep false positives.

## Dependencies
- Depends on `rv.h`, the monitor list and interface mutex, tracefs/seq helpers, lockdep annotations, and public `struct rv_reactor` callbacks.
- Reactor modules such as `reactor_panic.c` and `reactor_printk.c` integrate through the exported registration functions.

## Integration Points
- Every monitor directory receives a `reactors` selector when reactors are configured.
- Monitor runtimes call `rv_react()` when a DA/HA/LTL violation is detected.

## Risks
- Swapping reactors while monitors run must synchronize by disabling/re-enabling to avoid stale callback use.
- Container reactor switching currently enables all nested monitors if the container was enabled, as noted in the source comment.
- Name buffer limits must stay aligned with `MAX_RV_REACTOR_NAME_SIZE`.

## Test/Build Signals
- Build signal is successful compilation with reactor support and dynamic reactor modules.
- Runtime signals are `available_reactors` showing `nop` plus loaded reactors, bracketed selected reactors per monitor, and expected reaction behavior when `reacting_on` is toggled.
