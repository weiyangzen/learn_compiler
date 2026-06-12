# Research: sources/linux/kernel/trace/fgraph.c

## Purpose

`fgraph.c` implements function graph tracing infrastructure: it intercepts function entry and return, replaces return addresses with a return handler, stores original return metadata on per-task shadow stacks, dispatches registered `struct fgraph_ops` callbacks, and supports unwinders, task lifecycle hooks, CPU hotplug, suspend/hibernate protection, and per-ops entry data.

## Important APIs/Data Structures

- Shadow stack layout uses `struct ftrace_ret_stack` frames plus encoded metadata words in `task_struct::ret_stack`.
- Encoding constants include `FGRAPH_FRAME_OFFSET_*`, `FGRAPH_TYPE_*`, `FGRAPH_INDEX_*`, `FGRAPH_DATA_*`, `SHADOW_STACK_SIZE`, and `SHADOW_STACK_MAX_OFFSET`.
- Global graph state includes `kill_ftrace_graph`, `ftrace_graph_active`, `fgraph_stack_cachep`, `fgraph_array[]`, `fgraph_array_bitmask`, and an LRU index table for `fgraph_ops::idx`.
- Exported helper surface includes `fgraph_reserve_data()`, `fgraph_retrieve_data()`, `fgraph_retrieve_parent_data()`, `fgraph_get_task_var()`, `ftrace_graph_get_ret_stack()`, `ftrace_graph_top_ret_addr()`, `ftrace_graph_ret_addr()`, `fgraph_init_ops()`, `register_ftrace_graph()`, and `unregister_ftrace_graph()`.
- Static calls and static keys (`fgraph_func`, `fgraph_retfunc`, `fgraph_do_direct`) optimize the common single-ops case.

## Control Flow

- Registration with `register_ftrace_graph()` allocates the shadow-stack slab cache, initializes CPU hotplug support, assigns a `fgraph_ops` index, starts graph tracing if this is the first user, initializes per-task stacks or per-ops task vars, and attaches sub-ops to the shared `graph_ops`.
- Function entry goes through `function_graph_enter_regs()`: it takes recursion protection, pushes a return frame with `ftrace_push_return_trace()`, calls each active `entryfunc`, tracks which ops require return callbacks in a bitmap word, and unwinds the push if no callback wants the return.
- `ftrace_push_return_trace()` checks graph liveness and stack capacity, writes a reserved metadata word, stores original return address/function/return slot, and updates `curr_ret_stack` with barriers so interrupt unwinders see a consistent stack.
- Return handling goes through `ftrace_return_to_handler()` into `__ftrace_return_to_handler()`: it pops the matching frame, restores the original instruction pointer into fregs when present, dispatches `retfunc` callbacks for bitmap-selected ops, then moves `curr_ret_stack` back and decrements depth.
- Per-entry data is reserved by an entry callback with `fgraph_reserve_data()` and recovered by the corresponding return callback with `fgraph_retrieve_data()` or parent-depth variant.
- Task lifecycle code allocates or frees ret stacks for idle tasks, new tasks, and exiting tasks; start-up also registers a sched-switch tracepoint used to account sleep time when configured.
- Unregistration removes ftrace subops, releases the index, switches direct-call optimization state, and tears down notifier/sched-switch hooks when the last graph user exits.

## Dependencies

- ftrace core: `ftrace_ops`, ftrace filters/subops, direct calls, graph trampolines, recursion guards, startup/shutdown commands.
- Task infrastructure: `task_struct` ret stack fields, task iteration, idle task handling, tasklist lock, trace overrun counters.
- Scheduler tracepoint `sched_switch` for sleep time accounting.
- CPU hotplug state registration for initializing idle ret stacks on online CPUs.
- PM notifier infrastructure to pause/unpause graph tracing around hibernation.
- Architecture hooks/macros for return-to-handler, frame pointer checks, ftrace regs, and optional graph caller enable/disable.

## Integration Points

- fprobe uses `register_ftrace_graph()` and per-entry data helpers to implement exit handlers for function probes.
- Stack unwinders use `ftrace_graph_top_ret_addr()` and `ftrace_graph_ret_addr()` to translate graph return-handler addresses back to original returns.
- Dynamic ftrace PID filtering can wrap graph entry callbacks through `fgraph_pid_func()` and update static calls with `fgraph_update_pid_func()`.
- External graph tracers register `struct fgraph_ops` instances and may use `fgraph_init_ops()` to initialize their embedded `ftrace_ops`.
- Architecture code calls into `function_graph_enter_regs()` on function entry and `ftrace_return_to_handler()` on instrumented function return.

## Risks

- Shadow-stack corruption is severe: bad offsets or frame pointer mismatches stop graph tracing and may redirect to `panic`.
- Memory ordering around `curr_ret_stack` updates is subtle because interrupts and unwinders may inspect partially updated stacks.
- Capacity limits are fixed by a 4 KiB shadow stack and encoded field widths; overflows increment `trace_overrun` and skip tracing.
- Multiple graph users rely on the bitmap/index scheme and the LRU index allocator; index leaks or stale `fgraph_array` entries can dispatch wrong callbacks.
- Direct-call optimization must be disabled for multiple graph users and restored correctly for the single-user case.
- Task stack allocation during graph startup races with task iteration and CPU hotplug; failures can leave tracing partially unavailable.

## Test/Build Signals

- Build coverage should include dynamic ftrace, static call, function graph retval, architecture fregs/frame-pointer configurations, and direct-call support.
- Runtime tests should register one and multiple `fgraph_ops`, verify entry/return callback pairing, exercise `fgraph_reserve_data()` and retrieval, and confirm unregister restores stubs.
- Stress tests should cover deep recursion, tail calls, interrupts during graph tracing, task creation/exit while graph tracing is active, CPU hotplug, PID filtering, and hibernation pause/resume.
- Unwinder tests should verify `ftrace_graph_ret_addr()` returns original addresses when the stack contains `return_to_handler`.
