# Research: sources/linux/kernel/trace/rethook.c

## Purpose
`rethook.c` implements the generic return-hook infrastructure used by facilities such as kretprobes and ftrace-based return instrumentation. It manages reusable `rethook_node` objects, attaches return trampolines to the current task, invokes registered return handlers, and recycles nodes safely across RCU and task exit.

## Important APIs/Data Structures
- `struct rethook` owns handler data, an RCU-protected handler pointer, and an `objpool` of nodes.
- `struct rethook_node` represents one in-flight return hook on a task's return-address shadow stack.
- `rethook_alloc()` allocates a `struct rethook` and initializes its node pool.
- `rethook_stop()` disables new handler use by publishing a `NULL` handler.
- `rethook_free()` stops the hook and defers pool teardown with `call_rcu()`.
- `rethook_try_get()` obtains an unused node from the pool; callers must have preemption disabled.
- `rethook_hook()` asks architecture code to redirect the return path and links the node into `current->rethooks`.
- `rethook_trampoline_handler()` is called from architecture trampolines and runs the handlers.
- `rethook_find_ret_addr()` and `rethook_flush_task()` support stack unwinding and task cleanup.

## Control Flow
Allocation validates the handler, node size, and node count, initializes the `rethook`, assigns handler data, and creates an object pool whose initializer points each node back to its owning hook. Users acquire a node with `rethook_try_get()`, prepare the architecture-specific return patch through `rethook_hook()`, and leave the node on the current task's lockless list.

When the instrumented function returns, the architecture trampoline calls `rethook_trampoline_handler()`. The handler finds the original return address, restores the instruction pointer, disables preemption without tracing, walks matching nodes on the task's shadow stack, invokes any still-active handler callbacks, lets architecture code fix stack-frame return state if necessary, unlinks the consumed nodes, and recycles each node.

On task death, `rethook_flush_task()` drains any leftover nodes from the task and recycles them. On rethook teardown, `rethook_stop()` prevents handler lookup; later recycled nodes are dropped from the pool through an RCU callback rather than returned for reuse.

## Dependencies
- Public rethook types and architecture hooks from `linux/rethook.h`.
- Object pool allocation via `objpool_init()`, `objpool_pop()`, `objpool_push()`, and `objpool_drop()`.
- Per-task `rethooks` llist storage and task state helpers.
- RCU for safe handler and pool lifetime transitions.
- Architecture functions such as `arch_rethook_prepare()`, `arch_rethook_trampoline`, and optional `arch_rethook_fixup_return()`.
- `NOKPROBE_SYMBOL()` annotations prevent recursive probing of critical rethook paths.

## Integration Points
- Kretprobe/ftrace users allocate rethooks and provide `rethook_handler_t` callbacks.
- Architecture trampoline implementations call `rethook_trampoline_handler()` with registers and frame identity.
- Stack tracing can call `rethook_find_ret_addr()` to recover original return addresses hidden by trampolines.
- Task teardown calls `rethook_flush_task()` so hooks for never-returning functions do not leak nodes.

## Risks
- Correctness depends on architecture code preparing and restoring return state consistently.
- `rethook_try_get()` rejects non-RCU-watching contexts under relevant configs; callers must handle a `NULL` node.
- Handler lifetime is RCU-managed, so user data referenced by `rh->data` must remain valid until handlers can no longer run.
- The trampoline asserts if it cannot find a return address, because that indicates corrupted return-hook state.
- Callers must disable preemption around node acquisition and hook setup as required by the API contract.

## Test/Build Signals
- Build coverage depends on architecture rethook support and users such as kprobes/ftrace.
- Runtime failures show up as `WARN_ON_ONCE()` or the fatal missing-return-address `BUG_ON(1)` path.
- Stack traces through return-hooked functions should recover original addresses via `rethook_find_ret_addr()`.
- Task-exit paths should not leak in-flight nodes after `rethook_flush_task()`.
