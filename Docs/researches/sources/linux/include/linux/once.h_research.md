# Research: sources/linux/include/linux/once.h

## Purpose
Provides helpers for executing warning or initialization-like code only once per call site, with optional static-key optimization.

## Important APIs/data structures
Macros include `DO_ONCE`, `DO_ONCE_LITE`, `get_random_once`, `get_random_once_wait`, and related internal helpers that use static state, atomic/locking primitives, and static branches when configured.

## Control flow
At a call site, the macro checks per-site state; the first caller runs the supplied function or expression and publishes completion, while later callers skip the body with minimal overhead.

## Dependencies
Depends on atomic operations, mutex/spinlock or static key support, jump labels, random helpers for random-once variants, and `once_lite.h` for lightweight behavior.

## Integration points
Integrates one-time initialization/warning patterns across kernel subsystems without open-coded static booleans.

## Risks
The guarded function must tolerate concurrent first-call attempts according to the macro's synchronization. Arguments with side effects may not run after the first call, which must be intentional.

## Test/build signals
Build signals are macro expansion under static-key and non-static-key configs. Runtime signals include exactly-once execution and no repeated warnings/initialization work.
