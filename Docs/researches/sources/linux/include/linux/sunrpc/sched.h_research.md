# Research: sources/linux/include/linux/sunrpc/sched.h

## Purpose
Declares the asynchronous RPC task scheduler, wait queues, timeout policy, task setup, task flags, and rpciod/xprtiod workqueue interfaces.

## Important APIs/data structures
`struct rpc_message`, `rpc_timeout`, `rpc_task`, `rpc_call_ops`, `rpc_task_setup`, `rpc_timer`, and `rpc_wait_queue` are central. APIs create/run/execute/cancel tasks, sleep and wake tasks on queues, delay tasks, allocate/free task buffers, manage rpciod, initialize wait queues, and handle swap activation.

## Control flow
A caller sets up an `rpc_task`, optional callbacks, credentials, client, and workqueue. The scheduler runs `tk_action`, sleeps tasks on prioritized wait queues for transport or timeout events, wakes them via callbacks, records status, and releases calldata when complete.

## Dependencies
Depends on timers, ktime, spinlocks, wait-bit helpers, workqueues, XDR, credentials, clients, transports, and optional debug/trace naming.

## Integration points
Used by all SUNRPC client calls, backchannel tasks, transport binding/connect/send/receive waits, and NFS asynchronous operations.

## Risks
Task runstate bits, reference counts, callback ordering, and waitqueue locking are concurrency-sensitive. Flag choices alter cancellation, soft timeout, retransmit, and connection behavior.

## Test/build signals
Async and sync RPC tests, timeout/retry behavior, task cancellation, lockdep on wait queues, rpciod lifecycle, and NFS stress workloads are important signals.
