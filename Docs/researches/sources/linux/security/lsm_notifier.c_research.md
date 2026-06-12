# Research: sources/linux/security/lsm_notifier.c

## Purpose
This file implements a blocking notifier chain for LSM lifecycle events. It lets kernel components register for notifications such as all enabled LSMs completing initialization.

## Important APIs/Data Structures
- `blocking_lsm_notifier_chain` is the static `BLOCKING_NOTIFIER_HEAD`.
- `call_blocking_lsm_notifier()` emits an event and data pointer to all registered listeners.
- `register_blocking_lsm_notifier()` and `unregister_blocking_lsm_notifier()` manage listeners.

## Control Flow
Callers register a `notifier_block`. Event producers call `call_blocking_lsm_notifier()`, which forwards the event through `blocking_notifier_call_chain()`. Unregistration removes the block from the chain.

## Dependencies
The file depends on Linux notifier infrastructure and security event definitions from `<linux/security.h>`.

## Integration Points
`lsm_init.c` calls `call_blocking_lsm_notifier(LSM_STARTED_ALL, NULL)` during the late initcall after all enabled LSMs are activated. The functions are exported for other kernel code.

## Risks
Blocking notifier callbacks can sleep and can delay initialization or event propagation. Callers must ensure event data lifetime remains valid for synchronous notifier invocation.

## Test/Build Signals
Compilation validates exported notifier APIs. Runtime tests can register a notifier and verify receipt of `LSM_STARTED_ALL` during late LSM initialization.
