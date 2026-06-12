# Research: sources/linux/net/rxrpc/call_state.c

## Purpose

`call_state.c` centralizes call completion and abort state transitions. It provides the small set of helpers that mark a call successful, locally aborted, failed before publication, or generally complete, and ensures socket notification happens once.

## Important APIs and Data Structures

- `rxrpc_set_call_completion()` writes `abort_code`, `error`, and `completion`, transitions the call to `RXRPC_CALL_COMPLETE`, traces completion, wakes waiters, and notifies the socket.
- `rxrpc_call_completed()` marks a successful completion.
- `rxrpc_abort_call()` marks a local abort and sends an ABORT packet if the call has been exposed.
- `rxrpc_prefail_call()` marks allocation/setup failures complete and released before normal publication.
- The main data structure is `struct rxrpc_call`, especially `_state`, `completion`, `abort_code`, `error`, `flags`, `waitq`, `cid`, and `call_id`.

## Control Flow

Normal completion paths call `rxrpc_call_completed()`, which delegates to `rxrpc_set_call_completion()` with success fields. Error paths call `rxrpc_set_call_completion()` directly with the appropriate completion class, abort code, and errno. Local abort paths call `rxrpc_abort_call()`, which traces the abort, attempts completion as locally aborted, and sends a wire ABORT only if the call was exposed to the peer.

`rxrpc_set_call_completion()` is idempotent: if the state is already `RXRPC_CALL_COMPLETE`, it returns false and does not notify again. `rxrpc_prefail_call()` is the exceptional setup-failure path; it writes completion data and `_state` directly, then sets `RXRPC_CALL_RELEASED` so the object can be destroyed without going through normal socket release.

## Dependencies

The file depends on the acquire/release state helpers in `ar-internal.h`, tracing, wait queues, socket notification through `rxrpc_notify_socket()`, and ABORT output through `rxrpc_send_abort_packet()`.

## Integration Points

Completion helpers are used by call input, call events, socket release, connection abort propagation, incoming preallocation discard, client setup errors, and namespace teardown assertions. Recvmsg and sendmsg observe the completion fields after seeing complete state. Connection and call cleanup paths require calls to be complete before final `put`.

## Risks

The main risk is violating the one-way completion transition. Completion data must be visible before state becomes complete; `rxrpc_set_call_state()` in the header supplies the release barrier. Calling `rxrpc_prefail_call()` on a normally published call would skip normal release accounting. Sending ABORT only for exposed calls is important because unexposed client calls have no peer-visible call number. Double completion should remain harmless, but callers must not rely on repeated notifications.

## Test and Build Signals

Signals include successful socket wakeups on normal completion, remote/local abort reporting through recvmsg, one ABORT packet for exposed local aborts, no ABORT for unexposed prefail paths, and no cleanup assertions about incomplete calls. Race testing should include simultaneous timeout, remote abort, socket close, and local abort proposal.
