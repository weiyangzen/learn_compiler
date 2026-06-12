# Research: sources/linux/fs/ocfs2/dlm/dlmast.c

## Purpose
`dlmast.c` implements DLM AST and BAST queueing and delivery for local and remote nodes. ASTs notify lock owners of granted locks/conversions; BASTs notify holders that another request is blocked and they should downconvert.

## Important APIs/Data Structures
- `__dlm_queue_ast()` and `dlm_queue_ast()` queue lock ASTs on `dlm->pending_asts`, manage lock references, mark `ast_pending`, and cancel obsolete pending BASTs when a grant makes them unnecessary.
- `__dlm_queue_bast()` queues BASTs on `dlm->pending_basts`, manages lock references, and marks `bast_pending`.
- `dlm_do_local_ast()` updates LVB state if needed and invokes the local AST callback.
- `dlm_do_remote_ast()` updates LVB state and sends a proxy AST message to the remote lock owner.
- `dlm_do_local_bast()` invokes the local BAST callback with the blocked mode.
- `dlm_proxy_ast_handler()` handles incoming proxy AST/BAST messages, finds the local lock resource and lock, updates conversion/grant state, copies LVB data when requested, and invokes local callbacks.
- `dlm_send_proxy_ast_msg()` serializes `struct dlm_proxy_ast` and sends it via `o2net_send_message_vec()`.

## Control Flow
- When lock state changes, DLM core queues ASTs/BASTs under `dlm->ast_lock`. Queueing takes an extra lock reference so pending callback lists remain valid.
- `dlm_should_cancel_bast()` decides whether a newly queued AST obsoletes a pending BAST, such as when a lock downconverts to NL before the BAST is sent.
- Local AST delivery verifies the lock belongs to this node, updates or clears LVB flags, and calls the lock's AST function.
- Remote AST delivery sends a `DLM_PROXY_AST_MSG` through o2net to the node recorded in the migratable lock cookie state.
- Incoming proxy ASTs validate domain liveness, name length, AST type, LVB flag combinations, lock resource state, and lock membership in converting/blocked/granted lists. ASTs move converted locks to granted and update lock mode before invoking the local AST.
- Send completion treats `DLM_RECOVERING` and `DLM_MIGRATING` from the target as fatal consistency failures and ignores some stale-lock responses such as `DLM_IVLOCKID`.

## Dependencies
- Uses cluster heartbeat, node manager, and TCP messaging (`o2net_send_message_vec`) for remote AST transport.
- Depends on `dlmapi.h` for modes, status values, callbacks, and LVB flags.
- Depends heavily on `dlmcommon.h` for `struct dlm_ctxt`, `struct dlm_lock_resource`, `struct dlm_lock`, proxy message definitions, lock cookies, state flags, list membership, and reference helpers.
- Requires DLM locking discipline: `dlm->ast_lock`, `res->spinlock`, and individual `lock->spinlock`.

## Integration Points
- DLM lock/convert/unlock and thread code enqueue AST/BAST work through these helpers.
- O2NET handler registration elsewhere binds `DLM_PROXY_AST_MSG` to `dlm_proxy_ast_handler()`.
- Remote nodes receive AST/BAST events as synchronous O2NET messages and respond with DLM status codes.
- LVB state is synchronized between lock resources and caller lock status blocks during AST delivery.

## Risks
- Callback invocation happens after intricate list and lock state updates; wrong lock ordering can deadlock or call callbacks with inconsistent lock modes.
- BAST cancellation relies on `highest_blocked`, current lock type, and pending list state; incorrect cancellation can cause missed downconvert pressure or redundant callbacks.
- Proxy AST handler accepts network data and must reject invalid names, invalid type, contradictory LVB flags, and stale locks without corrupting local lock queues.
- Remote `DLM_RECOVERING`/`DLM_MIGRATING` responses are treated as serious consistency bugs, so recovery state transitions must coordinate with AST sends.
- LVB get/put flags must be cleared or copied exactly once to avoid stale lock value propagation.

## Test/Build Signals
- Build with `dlmast.o` included in the DLM Makefile validates exported/internal prototypes.
- Tests should cover local AST, local BAST, remote proxy AST, remote proxy BAST, convert-to-granted transitions, stale unknown-lock proxy messages, LVB GET transfer, invalid LVB flag combinations, and AST/BAST cancellation cases.
- Concurrency stress should exercise AST and BAST pending lists while locks are converted, cancelled, unlocked, and recovered.
