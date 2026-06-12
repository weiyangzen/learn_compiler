# Research: sources/linux/net/sunrpc/sched.c

## Purpose
`sched.c` implements SunRPC task scheduling for synchronous and asynchronous client-side RPC work. It provides task allocation, wait queues, timers, wakeup primitives, the task finite-state-machine executor, RPC buffer allocation, and the `rpciod`/`xprtiod` workqueues.

## Important APIs/Data Structures
- `struct rpc_task` is the executable RPC state machine object with action/callback pointers, wait state, status fields, credentials, transport references, and statistics.
- `struct rpc_wait_queue` supports normal and priority queues, timer lists, queue length, and spinlock protection.
- `rpc_task_slabp`, `rpc_buffer_slabp`, `rpc_task_mempool`, and `rpc_buffer_mempool` provide guaranteed allocation reserves.
- Exported scheduling APIs include wait queue init/destroy, sleep/wake helpers, `rpc_delay`, `rpc_wait_for_completion_task`, `rpc_exit`, `rpc_put_task`, `rpc_put_task_async`, and `xprtiod_workqueue`.
- Internal lifecycle helpers include `rpc_new_task`, `rpc_execute`, `rpc_malloc`, `rpc_free`, `rpc_init_mempool`, and `rpc_destroy_mempool`.

## Control Flow
Tasks are created by `rpc_new_task`, initialized in `rpc_init_task`, and made active by `rpc_execute`. Synchronous tasks run `__rpc_execute` directly after being made runnable; asynchronous tasks are queued to `rpciod_workqueue` and run through `rpc_async_schedule`.

The executor repeatedly chooses `tk_action` or a pending `tk_callback`, redirects to `rpc_exit_task` when `tk_rpc_status` is set, runs the action, and either continues, sleeps, or releases the task. When a task sleeps, it is inserted in a wait queue with optional timeout. Wake helpers remove it, clear queued state, and either queue async work or wake a synchronous waiter.

Timed waits are managed by per-wait-queue delayed work. `__rpc_queue_timer_fn` walks the timer list, marks expired tasks `-ETIMEDOUT`, wakes them, and re-arms the queue timer to the next expiration. Task completion clears `RPC_TASK_ACTIVE` and wakes threads waiting in `rpc_wait_for_completion_task`.

## Dependencies
The file depends on Linux workqueues, mempools, slab allocation, wait-bit APIs, freezer-aware sleeps, credentials, xprt helpers, RPC client/task headers, metrics accounting, and SunRPC tracepoints. It uses `sunrpc.h` for `struct rpc_buffer`.

## Integration Points
- RPC clients and rpcbind use the task setup, execution, sleep, and wake APIs for all async and sync calls.
- Transport code relies on wait queues for connection, binding, congestion, and slot availability.
- `rpc_pipe.c` uses `rpciod_workqueue` for delayed upcall timeouts.
- `stats.c` receives per-task metrics from `rpc_exit_task` when task-specific counting is not supplied.
- `sunrpc_syms.c` initializes and destroys the scheduler mempools/workqueues during module load/unload.

## Risks
- Queue state is protected by spinlocks but also read locklessly; the paired barriers around queued/running state are critical.
- Async tasks may be freed after the executor clears running state, so code after that point must avoid dereferencing stale task pointers.
- Timer cancellation and task wakeup must remain ordered to avoid timeout work resurrecting or double-waking tasks.
- `rpc_release_task` has subtle reference counting differences for sync versus async tasks and waits for completion observers.
- Workqueue memory reclaim paths use special GFP masks and `PF_MEMALLOC`; allocator changes can deadlock rpciod if they sleep in unsafe contexts.

## Test/Build Signals
- Build signals include successful tracepoint creation, workqueue symbol exports, and mempool initialization.
- Runtime signals include async task execution on `rpciod`, sync task sleep/wake without missed wakeups, timeout delivery, cancellation through `rpc_signal_task`/`rpc_task_try_cancel`, and cleanup on `rpc_destroy_mempool`.
- Stress tests should cover many tasks from the same owner on priority queues, timeout races with wakeups, allocation fallback to mempools, and recursive RPC task execution.
