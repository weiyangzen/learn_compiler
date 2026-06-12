# Research: sources/linux/arch/powerpc/platforms/powernv/opal-async.c

## Purpose
This file manages OPAL asynchronous completion tokens. It allocates bounded token slots, tracks their state transitions, waits for matching completion messages, and frees tokens safely even when callers abandon them.

## Important APIs/Data Structures
- `enum opal_async_token_state`: `UNALLOCATED`, `ALLOCATED`, `DISPATCHED`, `ABANDONED`, `COMPLETED`.
- `struct opal_async_token`: per-token state plus stored `struct opal_msg` response.
- Exported API:
  - `opal_async_get_token_interruptible()`
  - `opal_async_release_token()`
  - `opal_async_wait_response()`
  - `opal_async_wait_response_interruptible()`
- Initialization path `opal_async_comp_init()`.
- Completion notifier `opal_async_comp_event()`.

## Control Flow
- `opal_async_comp_init()` locates `/ibm,opal`, reads the `opal-msg-async-num` property, allocates the token array, registers an OPAL message notifier for `OPAL_MSG_ASYNC_COMP`, and initializes a semaphore sized to the token pool.
- `opal_async_get_token_interruptible()` blocks on the semaphore, then scans for the first `UNALLOCATED` token and marks it `ALLOCATED`.
- `opal_async_wait_response_interruptible()` performs the critical transition from `ALLOCATED` to `DISPATCHED` the first time a caller waits, then sleeps until completion.
- `opal_async_wait_response()` is the simpler non-interruptible waiter; it wakes the OPAL poller before sleeping.
- `opal_async_release_token()` either:
  - immediately frees `ALLOCATED` or `COMPLETED` tokens, or
  - marks a `DISPATCHED` token as `ABANDONED` so completion processing will release it later.
- `opal_async_comp_event()` runs in interrupt context:
  - filters for `OPAL_MSG_ASYNC_COMP`.
  - extracts the token from `params[0]`.
  - marks the token `COMPLETED`.
  - if it was `ABANDONED`, frees it immediately.
  - otherwise copies the completion message and wakes waiters.

## Dependencies
- OPAL message-notifier infrastructure, device-tree access for `/ibm,opal`, wait queues, semaphores, and spinlocks.
- Callers that honor the required protocol when an OPAL call returns `OPAL_ASYNC_COMPLETION`.

## Integration Points
- Exports token-management APIs for other OPAL clients.
- Integrates with the global OPAL message path through `opal_message_notifier_register()`.
- Uses `opal_wake_poller()` to compensate for systems where OPAL completion interrupts are missing or delayed.

## Risks
- Correctness depends on callers obeying the rule that any asynchronously dispatched token must be waited on before reuse.
- Token completion indexing assumes firmware never returns an out-of-range token.
- The abandoned-token path is subtle but necessary to avoid leaks when waiters are interrupted or exit early.

## Test/Build Signals
- Built unconditionally as part of the core PowerNV OPAL support.
- Initialized via `opal_async_comp_init()` from the platform bringup path elsewhere.
- Runtime evidence is successful token allocation, notifier registration, and completion wakeups for asynchronous OPAL services.

