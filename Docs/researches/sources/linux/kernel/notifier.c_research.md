# Research: sources/linux/kernel/notifier.c

## Purpose
`notifier.c` implements the kernel's generic notifier-chain infrastructure: priority-ordered callback lists used by subsystems to broadcast events. It provides atomic, blocking, raw, and SRCU notifier variants, plus the architecture/debug `die_chain` used by trap/oops paths.

## Important APIs/Data Structures
- `struct notifier_block` entries are inserted by descending `priority` and invoked through `notifier_call`.
- `notifier_chain_register()`, `notifier_chain_unregister()`, `notifier_call_chain()`, and `notifier_call_chain_robust()` are the shared internal primitives.
- Atomic APIs: `atomic_notifier_chain_register()`, `_unique_prio()`, `_unregister()`, `_call_chain()`, and `_call_chain_is_empty()`.
- Blocking APIs: `blocking_notifier_chain_register()`, `_unique_prio()`, `_unregister()`, `_call_chain()`, and `_call_chain_robust()`.
- Raw APIs leave synchronization to callers: `raw_notifier_chain_register()`, `_unregister()`, `_call_chain()`, and `_call_chain_robust()`.
- SRCU APIs: `srcu_notifier_chain_register()`, `_unregister()`, `_call_chain()`, and `srcu_init_notifier_head()`.
- `die_chain`, `notify_die()`, `register_die_notifier()`, and `unregister_die_notifier()` expose a trap/debug notifier chain.

## Control Flow
Registration walks the list until it finds the first lower-priority entry, rejects duplicate notifier blocks, optionally rejects duplicate priorities, links the new entry with `rcu_assign_pointer()`, and emits a notifier tracepoint. Unregistration removes a matching entry and variant-specific wrappers wait for readers where needed. Call paths dereference the head, invoke callbacks in priority order, increment optional call counters, and stop early when a callback returns `NOTIFY_STOP_MASK`. Robust call paths first send the "up" event and, if a callback stops the chain, send a rollback "down" event to already-called notifiers.

## Dependencies
- `linux/notifier.h` supplies notifier head types and return-code semantics.
- RCU/SRCU primitives protect lockless readers in atomic and SRCU chains.
- Spinlocks, rwsems, or mutexes provide writer serialization depending on chain type.
- `trace/events/notifier.h` records registration, unregistration, and callback execution.
- `CONFIG_DEBUG_NOTIFIERS` validates callback addresses before invocation.
- `linux/kdebug.h` and `die_args` integrate the `die_chain` with trap handling.

## Integration Points
- Exported GPL symbols are consumed across kernel subsystems that need event fan-out.
- `notify_die()` is called from low-level exception/oops paths and relies on RCU being in a watching state.
- Blocking and SRCU chains support process-context callbacks that may sleep; atomic chains support atomic-context callbacks.
- Raw chains are intended for specialized callers that already hold the right lock.

## Risks
- Raw notifier chains are unsafe unless every caller supplies correct locking.
- Robust rollback requires the chain not to change between forward and rollback calls; the code explicitly rules out RCU for that path.
- Callback return values control propagation, so an unexpected `NOTIFY_STOP_MASK` can hide later consumers.
- This source contains a duplicated `int ret;` declaration in `atomic_notifier_call_chain()` and an extra comment terminator before the SRCU section; those are build-level hazards in this subset as shown.

## Test/Build Signals
- Build coverage should catch syntax issues and duplicate declarations.
- Runtime validation includes notifier tracepoints, duplicate-registration `WARN()`, and `CONFIG_DEBUG_NOTIFIERS` invalid-callback warnings.
- Functional tests should cover priority ordering, unique-priority rejection, unregister synchronization, STOP handling, and robust rollback call counts.
