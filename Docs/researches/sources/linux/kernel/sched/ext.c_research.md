# Research: sources/linux/kernel/sched/ext.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_e56f33b78975_0001: lines 1-8986
- chunk_40045144bedb_0002: lines 8987-9953

## Synthesized Findings

### chunk_e56f33b78975_0001 lines 1-8986

# Chunk Research: chunk_e56f33b78975_0001

Source path: `sources/linux/kernel/sched/ext.c`  
Line range: 1-8986

## Scope And Role

This chunk contains almost all of Linux's sched_ext core implementation: global scheduler-instance state, task and dispatch-queue lifecycle management, the `ext_sched_class` hooks, cgroup and sub-scheduler support, enable/disable/error handling, sysfs/debug/lockup integration, BPF `struct_ops` registration, system integration, and the first large portion of BPF kfunc helpers. The file continues past this chunk, and the last visible section ends at the start of the `bpf_iter_scx_dsq_new` documentation.

## APIs And Entry Points

- Scheduler-class integration is exported through `DEFINE_SCHED_CLASS(ext)`, wiring enqueue/dequeue/yield/pick/put/set-next/select-rq/task-tick/hotplug/reweight/current-update hooks to sched_ext implementations.
- Core exported scheduler helpers include `ext_server_init()`, `scx_prio_less()` under `CONFIG_SCHED_CORE`, `task_should_scx()`, `scx_allow_ttwu_queue()`, `scx_rcu_cpu_stall()`, `scx_softlockup()`, `scx_hardlockup()`, `print_scx_info()`, and `init_sched_ext_class()`.
- Task lifecycle APIs used by scheduler core include `init_scx_entity()`, `scx_pre_fork()`, `scx_fork()`, `scx_post_fork()`, `scx_cancel_fork()`, `sched_ext_dead()`, and `scx_check_setscheduler()`.
- Cgroup/group-scheduling hooks, when configured, include `scx_tg_init()`, `scx_tg_online()`, `scx_tg_offline()`, `scx_cgroup_can_attach()`, `scx_cgroup_move_task()`, `scx_cgroup_cancel_attach()`, `scx_group_set_weight()`, `scx_group_set_idle()`, and `scx_group_set_bandwidth()`.
- Sysfs exposes global sched_ext state through `/sys/kernel/sched_ext` attributes `state`, `switch_all`, `nr_rejected`, `hotplug_seq`, and `enable_seq`; per-scheduler kobjects expose `ops` and `events`.
- BPF `struct sched_ext_ops` is registered via `bpf_sched_ext_ops`; registration calls `scx_enable()`, unregistration calls `scx_disable()` and flushes disable work, update is rejected with `-EOPNOTSUPP`.
- Visible BPF kfuncs include DSQ insertion and movement helpers: `scx_bpf_dsq_insert___v2()`, compatibility `scx_bpf_dsq_insert()`, `__scx_bpf_dsq_insert_vtime()`, compatibility `scx_bpf_dsq_insert_vtime()`, `scx_bpf_dispatch_nr_slots()`, `scx_bpf_dispatch_cancel()`, `scx_bpf_dsq_move_to_local___v2()`, compatibility `scx_bpf_dsq_move_to_local()`, `scx_bpf_dsq_move_set_slice()`, `scx_bpf_dsq_move_set_vtime()`, `scx_bpf_dsq_move()`, `scx_bpf_dsq_move_vtime()`, `scx_bpf_reenqueue_local()`, `scx_bpf_create_dsq()`, `scx_bpf_task_set_slice()`, `scx_bpf_task_set_dsq_vtime()`, `scx_bpf_kick_cpu()`, `scx_bpf_dsq_nr_queued()`, and `scx_bpf_destroy_dsq()`.
- Under `CONFIG_EXT_SUB_SCHED`, visible sub-scheduler APIs include `scx_bpf_sub_dispatch()`, child scheduler lookup/linkage, cgroup lifetime notifier registration, and parent attach/detach flows.

## Main State

- `scx_root` is the transitional global root scheduler pointer. Comments explicitly warn that naked dereferences are temporary while multi-scheduler support is being introduced.
- `scx_sched_all` and, under sub-scheduler support, `scx_sched_hash`, track active scheduler instances under `scx_sched_lock` plus `scx_enable_mutex` or RCU read-side protection.
- `scx_tasks` is a dedicated all-task list protected by `scx_tasks_lock`, used because disabling must safely walk tasks even after normal PID visibility is gone.
- Enable/disable state is modeled by `scx_enable_state_var` plus static keys `__scx_enabled` and `__scx_switched_all`; `scx_switching_all`, `scx_init_task_enabled`, `scx_nr_rejected`, `scx_hotplug_seq`, and `scx_enable_seq` expose global lifecycle progress.
- Each `struct scx_sched` owns per-node global DSQs, per-CPU scheduler state, per-CPU bypass DSQs, a user DSQ rhashtable, a helper kthread, watchdog timeout, exit info, bypass state, and optional sub-scheduler/cgroup metadata.
- Each task's `p->scx` fields carry state (`SCX_TASK_*`), DSQ membership, runnable-list membership, `ops_state` queueing/queued/dispatching state plus qseq, slice, DSQ vtime, weight, scheduler pointer, direct-dispatch state, migration holding/sticky CPU markers, and cgroup-move bookkeeping.
- Each rq's `rq->scx` state includes local DSQ, runnable list, deferred direct-dispatch locals, deferred reenqueue lists, kick cpumasks, `kick_sync`, balance flags, `nr_running`, `nr_immed`, `extra_enq_flags`, CPU online/release state, and dispatch helper state.

## Control Flow

### Enabling Root Sched

`scx_enable()` creates a singleton RT helper worker and runs either root or sub-scheduler enable work. Root enable (`scx_root_enable_workfn()`) serializes with `scx_enable_mutex`, allocates kick-sync arrays and a scheduler instance, publishes `scx_root` under CPU hotplug read lock, links the scheduler, calls optional `ops.init()`, validates hotplug sequence and ops flags, enters bypass mode, initializes cgroups and every task under `scx_fork_rwsem`, enables the static key, switches eligible tasks to `ext_sched_class`, leaves bypass mode, transitions to `SCX_ENABLED`, emits a kobject uevent, and increments `scx_enable_seq`. Failures after arming the scheduler route through `scx_error()` and the normal disable path so userspace receives structured exit info.

### Enabling Sub-Scheds

Sub-scheduler enable finds a parent scheduler for `ops->sub_cgroup_id`, allocates and links a child scheduler, calls child `ops.init()`, asks parent `ops.sub_attach()`, enters child bypass, maps the cgroup subtree to the child scheduler, initializes tasks for the child while they still belong to the parent, then atomically disables/exits them from the parent and enables them on the child. `SCX_TASK_SUB_INIT` and `scx_enabling_sub_sched` handle races with task exit between child init and enable.

### Disabling And Exit

`scx_error()`, sysrq reset, BPF unregister, lockup handlers, cgroup-offline notifications, and parent-exit propagation converge on `scx_disable()`. `scx_claim_exit()` atomically claims `exit_kind`, sets `aborting`, propagates parent exits to descendants, and queues irq work. The irq work optionally dumps state and queues scheduler helper work. Root disable enters bypass, waits for descendants, moves all tasks out of sched_ext, disables cgroup support, clears static keys, disables idle integration, calls `ops.exit()`, unlinks the scheduler, clears `scx_root`, deletes kobjects, frees kick syncs, and finally disables bypass. Sub-scheduler disable similarly bypasses its subtree, waits for descendants, moves tasks back to the parent scheduler, unlinks, emits parent `sub_detach`, calls child `ops.exit()`, and deletes kobjects.

### Enqueue, Dispatch, And Pick

`enqueue_task_scx()` marks a task runnable, updates rq counts, calls `ops.runnable()`, starts the deadline server if needed, and delegates to `do_enqueue_task()`. `do_enqueue_task()` selects among local, global, bypass, direct-dispatch, or BPF `ops.enqueue()` paths. If the BPF side accepts custody without immediate dispatch, the task transitions through `SCX_OPSS_QUEUEING` to `SCX_OPSS_QUEUED` and `SCX_TASK_IN_CUSTODY`.

`dispatch_enqueue()` is the central DSQ insert primitive. It supports local DSQs, per-node global DSQs, bypass DSQs, user DSQs, FIFO and vtime-priority ordering, `SCX_ENQ_HEAD`, `SCX_ENQ_PREEMPT`, `SCX_ENQ_IMMED`, DSQ sequence numbers for iterators, custody transitions, and release-store clearing of `ops_state`. Built-in DSQs reject vtime priority mode.

`balance_one()` tries to keep a runnable previous SCX task with remaining slice, consume local/global/bypass DSQs, call BPF `ops.dispatch()`, flush the per-CPU dispatch buffer, and protect against dispatch loops with `SCX_DSP_MAX_LOOPS`. `do_pick_task_scx()` runs balance with rq unpinned, queues deferred callbacks, handles higher-priority class interference, keeps previous task when requested, or pops the first local DSQ task.

### Dequeue, Reenqueue, And Migration

`dequeue_task_scx()` removes runnable state, resolves queueing/dispatching races via `ops_state`, calls `ops.stopping()`/`ops.quiescent()` when appropriate, adjusts rq counts, removes DSQ membership, and clears direct dispatch. `dispatch_dequeue()` handles tasks on DSQs, deferred direct-dispatch lists, and races with local-DSQ dispatch using `holding_cpu`.

Task movement among DSQs uses `task_can_run_on_remote_rq()`, `unlink_dsq_and_lock_src_rq()`, `move_remote_task_to_local_dsq()`, `move_local_task_to_local_dsq()`, and `move_task_between_dsqs()` to coordinate DSQ locks, rq locks, CPU affinity, migration-disabled tasks, offline rqs, and fallback to global DSQs.

Deferred work paths handle direct dispatch to remote local DSQs and reenqueue requests. `schedule_dsq_reenq()` queues local or user DSQ reenqueue work, `process_deferred_reenq_locals()` bounds repeated local reenqueues, `reenq_user()` cursor-walks user DSQs, and `run_deferred()` drains all pending deferred lists.

### Bypass Mode

Bypass mode is a forward-progress mechanism for disable, PM, and scheduler failures. `scx_bypass()` increments/decrements bypass depth, enables/disables bypass dispatch hosting, propagates bypass state to descendants, toggles per-CPU bypass flags, cycles runnable tasks through scheduler dequeue/enqueue to move them to bypass DSQs, and reschedules CPUs. Bypass suppresses BPF `select_cpu`, `enqueue`, `dispatch`, normal slice trust, kicks during PM, and custom core-sched ordering. A periodic bypass load-balancer redistributes overloaded per-CPU bypass DSQs across NUMA nodes.

### Watchdog, Lockups, And Debug

The watchdog uses a global delayed work with interval equal to half the shortest active scheduler timeout. It checks each rq runnable list for tasks that exceeded their scheduler's timeout and triggers `SCX_EXIT_ERROR_STALL`. The tick path detects watchdog work stalls. RCU stall, softlockup, and hardlockup hooks call `handle_lockup()` to disable sched_ext; hardlockup defers through irq work because `scx_sched_lock` is not NMI-safe.

Debug dumps collect scheduler exit context, optional BPF dump output, CPU state, task state, stack traces, and event counters into `scx_exit_info->dump` and tracepoints. SysRq-D walks all schedulers and calls the same dump path with `SCX_EXIT_NONE`.

## Dependencies

- Scheduler core dependencies: `struct rq`, `task_rq_lock()`, `rq_lock_irqsave()`, `sched_class` ordering, `activate_task()`, `deactivate_task()`, `set_task_cpu()`, `update_curr_common()`, `dl_server_*`, `rq_modified_*`, `wakeup_preempt()`, `resched_curr()`, `resched_cpu()`, `sched_update_tick_dependency()`, and core scheduling when `CONFIG_SCHED_CORE` is enabled.
- BPF dependencies: `bpf_struct_ops`, BTF verifier callbacks, BTF kfunc ID sets, `struct bpf_prog_aux`, `scx_prog_sched()`, verifier access control, and generated CFI stubs for `sched_ext_ops`.
- Concurrency primitives: raw rq spinlocks, raw spinlocks, mutexes, percpu rwsems, RCU, RCU work, irq work, delayed work, kthread workers, timers, atomics, static keys, memory barriers, acquire/release atomics, and lockdep assertions.
- Cgroup dependencies: task groups, cgroup task iteration, cgroup lifetime notifier, cgroup IDs, default hierarchy, and optional group scheduling/sub-scheduler configs.
- Data structures: rhashtable for sched and DSQ lookup, rbtrees for vtime priority DSQs, lists for DSQ/runnable/task iteration, llists for deferred DSQ frees, cpumasks for kicking and bypass balancing, seq_buf for dumps.
- External declarations and macros are heavily used from scheduler headers and sched_ext headers: `struct scx_sched`, `struct sched_ext_entity`, `struct scx_dispatch_q`, `SCX_*` constants, `scx_task_sched()`, `scx_task_on_sched()`, `scx_bypassing()`, `scx_enabled()`, `scx_idle_*`, and BPF-visible helper prototypes.

## Risks And Invariants

- The code has several explicit lock-order and race-sensitive protocols. `ops_state` transitions use acquire/release semantics to coordinate enqueue, dispatch, and dequeue. Violating these transitions can enqueue a task after dequeue or lose BPF custody notifications.
- `holding_cpu` and `sticky_cpu` are critical for distinguishing internal SCX migrations and DSQ-to-local transfers from concurrent dequeue. Incorrect clearing or reuse can corrupt task ownership or rq association.
- Direct dispatch relies on the per-CPU `direct_dispatch_task` marker and task-local `ddsp_dsq_id`/`ddsp_enq_flags`; stale state is explicitly cleared in multiple paths. Missing a clear can dispatch a later task using an old verdict.
- Bypass is designed for failure recovery and intentionally avoids mutexes/rwsems while the scheduler may be wedged. Any future bypass changes that introduce blocking locks risk deadlocking during disable or PM.
- `scx_root` usage is explicitly transitional for multi-scheduler support. Naked dereferences are safe only in narrow contexts and are called out as markers needing future per-scheduler association.
- DSQ destruction requires the DSQ to be empty, invalidates the ID, removes it from the rhashtable, and defers freeing through irq work plus RCU. Using a DSQ after invalidation or failing to quiesce deferred reenqueues risks UAF or dispatch to destroyed queues.
- BPF callbacks are verifier-constrained but still untrusted for return values, CPU IDs, flags, and errno. The chunk sanitizes CPU IDs, enqueue flags, dispatch batch overflow/underflow, invalid errno values, unsupported vtime on built-in DSQs, and illegal queue modes.
- Root enable is intentionally offloaded to an RT kthread because the enabling caller can become `SCHED_EXT` and starve under fair-class saturation. Changing this flow could reintroduce bootstrapping hangs.
- Sub-scheduler transitions are especially race-sensitive: cgroup subtree mapping, duplicate task iteration, exiting tasks, parent failure during child disable, and descendant disable waiting must stay consistent.
- Bypass load balancing and DSQ consumption loops include batching and abort checks to avoid live-lock under adversarial or broken BPF schedulers.

## Unresolved Cross-Chunk References

- The chunk ends immediately after the documentation header for `bpf_iter_scx_dsq_new`; the DSQ iterator creation/destruction/next kfunc implementation and any remaining kfunc sets are in the next chunk.
- `scx_kfunc_context_filter()` is referenced by visible kfunc ID sets but its definition is outside this line range.
- `__scx_bpf_select_cpu_and`, `scx_bpf_select_cpu_and`, and `scx_bpf_select_cpu_dfl` appear in the unlocked kfunc set, but their implementations are not visible in this chunk.
- `scx_read_events()` is forward-declared and used for sysfs and dumps here, but its visible definition lies after this chunk.
- String formatting helpers for BPF dump paths, including `__bstr_format()` and `bstr_format()`, are referenced by state structures and later kfuncs but are outside this chunk.
- File-level initialization after `init_sched_ext_class()`, including module init registration and later BTF kfunc group registration details, continues beyond this chunk.


### chunk_40045144bedb_0002 lines 8987-9953

# Chunk Research: chunk_40045144bedb_0002

Source path: `sources/linux/kernel/sched/ext.c`
Line range: 8987-9953

## Scope

This chunk covers the final part of `kernel/sched/ext.c`. It exposes many `sched_ext` BPF kfuncs, registers their BTF IDs, defines verifier-time kfunc context filtering, and performs late init for the scheduler extension subsystem. The visible kfunc surface includes DSQ iteration and peeking, asynchronous DSQ re-enqueue, formatted BPF exit/error/dump strings, CPU performance helpers, topology/cpumask helpers, task/rq accessors, a fast SCX clock, event aggregation, and an optional cgroup accessor.

The chunk starts inside the kernel-doc comment for `bpf_iter_scx_dsq_new()` and ends at `__initcall(scx_init)`.

## APIs And Entry Points

DSQ iterator and DSQ helpers:

- `bpf_iter_scx_dsq_new(struct bpf_iter_scx_dsq *it, u64 dsq_id, u64 flags, const struct bpf_prog_aux *aux)` initializes a BPF iterator over a user DSQ. It validates iterator layout assumptions with `BUILD_BUG_ON()`, clears `kit->dsq` for safe unconditional `next()`/`destroy()` callbacks, resolves the current `struct scx_sched` through `scx_prog_sched(aux)`, rejects non-user iterator flags, finds the target user DSQ, and initializes an internal cursor.
- `bpf_iter_scx_dsq_next(struct bpf_iter_scx_dsq *it)` returns the next queued task from the iterator's DSQ, or `NULL` if initialization failed. It holds `kit->dsq->lock` while advancing `nldsq_cursor_next_task()`.
- `bpf_iter_scx_dsq_destroy(struct bpf_iter_scx_dsq *it)` removes the cursor node from the DSQ list under the DSQ lock if the cursor was linked, then clears `kit->dsq`.
- `scx_bpf_dsq_peek(u64 dsq_id, const struct bpf_prog_aux *aux)` locklessly returns `dsq->first_task` for a user DSQ through `rcu_dereference()`. Built-in DSQs and missing user DSQs are treated as scheduler errors and return `NULL`.
- `scx_bpf_dsq_reenq(u64 dsq_id, u64 reenq_flags, const struct bpf_prog_aux *aux)` schedules asynchronous re-enqueue of tasks from a local or user DSQ. It validates `SCX_REENQ_*` flags, defaults an empty filter mask to `SCX_REENQ_ANY`, resolves the DSQ via `find_dsq_for_dispatch()`, and calls `schedule_dsq_reenq()`.
- `scx_bpf_reenqueue_local___v2(const struct bpf_prog_aux *aux)` is a compatibility wrapper for `scx_bpf_dsq_reenq(SCX_DSQ_LOCAL, 0, aux)`.

Formatted string and exit/dump helpers:

- `__bstr_format()` is the internal formatter shared by BPF exit/error/dump helpers. It validates BPF vararg size/alignment, copies packed arguments with `copy_from_kernel_nofault()`, prepares binary printf data with `bpf_bprintf_prepare()`, emits into a bounded buffer with `bstr_printf()`, and reports errors through `scx_error()`.
- `bstr_format()` adapts `__bstr_format()` to a `struct scx_bstr_buf`.
- `scx_bpf_exit_bstr()` formats a message and calls `scx_exit(..., SCX_EXIT_UNREG_BPF, exit_code, ...)`, letting a BPF scheduler request graceful unregistration.
- `scx_bpf_error_bstr()` formats a message and calls `scx_exit(..., SCX_EXIT_ERROR_BPF, 0, ...)`, marking a fatal BPF scheduler error.
- `scx_bpf_dump_bstr()` appends formatted BPF-provided text to the active dump line buffer and flushes through `ops_dump_flush()` on newline or buffer exhaustion. It rejects calls from CPUs other than `scx_dump_data.cpu`.

CPU, topology, task, rq, clock, event, and cgroup kfuncs:

- `scx_bpf_cpuperf_cap()` and `scx_bpf_cpuperf_cur()` return architecture-provided relative CPU capacity/frequency for valid SCX CPUs, defaulting to `SCX_CPUPERF_ONE` when no scheduler or invalid CPU is visible.
- `scx_bpf_cpuperf_set()` validates the target performance value, optionally locks the target rq when no rq is already locked by SCX, updates `rq->scx.cpuperf_target`, and calls `cpufreq_update_util()`. If SCX already holds an rq lock, the target must be that same rq to avoid lock ordering problems.
- `scx_bpf_nr_node_ids()` and `scx_bpf_nr_cpu_ids()` expose `nr_node_ids` and `nr_cpu_ids`.
- `scx_bpf_get_possible_cpumask()` and `scx_bpf_get_online_cpumask()` return trusted global cpumask pointers; `scx_bpf_put_cpumask()` is intentionally empty and exists for BPF acquire/release semantics.
- `scx_bpf_task_running()` tests whether `task_rq(p)->curr == p`; `scx_bpf_task_cpu()` returns `task_cpu(p)`.
- `scx_bpf_cpu_rq()` returns `cpu_rq(cpu)` for a valid CPU but emits a one-time deprecation warning on the scheduler, steering users to `scx_bpf_locked_rq()` or `scx_bpf_cpu_curr()`.
- `scx_bpf_locked_rq()` returns the rq currently locked by SCX, or emits an error and returns `NULL`.
- `scx_bpf_cpu_curr()` returns `rcu_dereference(cpu_rq(cpu)->curr)` for a valid CPU.
- `scx_bpf_now()` disables preemption, reads the current rq, and returns either cached `rq->scx.clock` when `SCX_RQ_CLK_VALID` is set or a fresh `sched_clock_cpu(cpu_of(rq))`.
- `scx_read_events()` aggregates selected per-CPU `struct scx_event_stats` counters from `sch->pcpu`.
- `scx_bpf_events()` snapshots system-wide SCX event stats under RCU, zero-fills when no root scheduler exists, clamps the BPF-provided output size to `sizeof(*events)`, and copies the result.
- Under `CONFIG_CGROUP_SCHED`, `scx_bpf_task_cgroup()` returns a referenced cgroup for a task's scheduler-visible `sched_task_group`, falling back to the default root cgroup if no scheduler exists or the task argument is not valid for the current SCX operation.

Registration and verifier hooks:

- `scx_kfunc_ids_any` lists generally callable kfuncs and their verifier flags, including implicit-argument, RCU, iterator, nullable-return, acquire, and release annotations.
- `scx_kfunc_set_any` binds that BTF ID set to `THIS_MODULE` and `scx_kfunc_context_filter`.
- `enum scx_kf_allow_flags` defines context-sensitive kfunc categories: unlocked, CPU-release, dispatch, enqueue, and select-CPU.
- `scx_kf_allow_flags[]` maps `struct sched_ext_ops` member offsets to allowed context-sensitive groups.
- `scx_kfunc_context_filter(const struct bpf_prog *prog, u32 kfunc_id)` is the verifier-time gate for SCX kfuncs.
- `scx_init()` registers kfunc sets for struct_ops, tracing, and syscall program types, initializes idle tracking, registers `bpf_sched_ext_ops`, registers the PM notifier, creates `/sys/kernel/sched_ext`, and creates the global sysfs attribute group.

## Control Flow

The DSQ iterator path is a three-call BPF iterator lifecycle. `new()` always clears the internal DSQ pointer before validation because BPF iterator `next()` and `destroy()` may be invoked even after `new()` returns an error. Successful initialization stores a DSQ pointer and a cursor configured with user flags. `next()` short-circuits if no DSQ exists; otherwise it locks the DSQ and advances the non-local DSQ cursor. `destroy()` similarly tolerates failed initialization and only unlinks the cursor if it is still present on a list.

DSQ peek and re-enqueue are separate paths. `scx_bpf_dsq_peek()` only allows custom user DSQs and intentionally performs a lockless snapshot read of the first task. `scx_bpf_dsq_reenq()` runs with preemption guarded, validates user flags, normalizes default filters, resolves built-in local or user DSQs through the dispatch lookup path, and defers actual re-enqueue to the scheduler's asynchronous reenq machinery.

The BPF string path is centralized. Exit and error helpers take `scx_exit_bstr_buf_lock`, resolve the scheduler, format into the shared exit buffer, and call `scx_exit()` with different exit kinds. The dump helper instead uses `scx_dump_data`, requires execution on the dump CPU, appends to an in-progress line buffer, and flushes on newline or full buffer.

CPU performance setters branch on current lock state. With no SCX rq lock held, `scx_bpf_cpuperf_set()` takes the target rq lock and updates the rq clock first. With an SCX rq lock already held, it refuses to operate on a different rq and updates the already-locked rq directly.

`scx_kfunc_context_filter()` first classifies a kfunc ID by membership in all SCX BTF sets it knows about, including sets defined outside this chunk. Non-SCX kfuncs are allowed. Syscall programs are allowed to call unlocked, select-CPU, idle, and "any" kfuncs. Non-struct-ops programs are otherwise limited to "any" and idle kfuncs. Struct-ops programs pass through during an early verifier phase before `prog->aux->st_ops` is set, are rejected if attached to non-SCX struct_ops, and finally are checked against `scx_kf_allow_flags[SCX_MOFF_IDX(moff)]` for the specific `sched_ext_ops` callback.

`scx_init()` is a linear initcall sequence with fail-fast returns. A failure in any kfunc registration, idle initialization, struct_ops registration, PM notifier registration, kset creation, or sysfs group creation aborts initialization and reports a `sched_ext:` error.

## State And Data Effects

- DSQ iterator state lives in the BPF-visible `struct bpf_iter_scx_dsq` storage reinterpreted as `struct bpf_iter_scx_dsq_kern`. It stores a DSQ pointer and cursor node; `destroy()` cleans up linked cursor state.
- `scx_bpf_dsq_peek()` reads `dsq->first_task` without locking. The returned pointer is a snapshot and may be stale by the time later DSQ operations run.
- `scx_bpf_dsq_reenq()` may schedule asynchronous movement/re-enqueue work for a DSQ through `schedule_dsq_reenq()`, but the actual queue mutations occur in helpers outside this chunk.
- `scx_exit_bstr_buf` is a global shared formatting buffer protected by `scx_exit_bstr_buf_lock` for exit/error BPF messages.
- `scx_dump_data.cursor` and `scx_dump_data.buf` are mutated by `scx_bpf_dump_bstr()` as dump text accumulates.
- `rq->scx.cpuperf_target` is updated by `scx_bpf_cpuperf_set()`, and `cpufreq_update_util()` is invoked to notify schedutil/cpufreq.
- `sch->warned_deprecated_rq` is set by `scx_bpf_cpu_rq()` after printing its one-time deprecation warning.
- `scx_bpf_events()` reads `scx_root` under RCU and copies an aggregate event snapshot into BPF-provided memory, clamped for ABI version skew.
- `scx_bpf_task_cgroup()` increments the returned cgroup reference with `cgroup_get()`.
- `scx_init()` mutates global kernel registration state: BTF kfunc registries, idle tracking, BPF struct_ops registry, PM notifier chain, and the `/sys/kernel/sched_ext` kset/sysfs group.

## Dependencies

- Earlier code in `ext.c` defines `scx_prog_sched()`, `find_user_dsq()`, `find_dsq_for_dispatch()`, `schedule_dsq_reenq()`, `scx_locked_rq()`, `scx_error()`, `scx_exit()`, `ops_cpu_valid()`, `ops_dump_flush()`, `dump_line()`, `destroy_dsq()`, and many BTF kfunc sets referenced by this chunk.
- Earlier DSQ cursor helpers such as `INIT_DSQ_LIST_CURSOR`, `nldsq_cursor_next_task()`, and `struct bpf_iter_scx_dsq_kern` define iterator correctness and lock/list invariants.
- `struct scx_bstr_buf`, `scx_exit_bstr_buf_lock`, `scx_dump_data`, `scx_kset`, `scx_global_attr_group`, `bpf_sched_ext_ops`, and `scx_pm_notifier` are declared earlier in the file.
- `sources/linux/kernel/sched/ext_internal.h` defines `SCX_OP_IDX()` and `SCX_MOFF_IDX()`, and owns core SCX structs including `struct scx_event_stats` and per-CPU scheduler state.
- `sources/linux/kernel/sched/ext_idle.c` defines and registers the idle/select-CPU kfunc sets referenced by `scx_kfunc_context_filter()` and called from `scx_init()` through `scx_idle_init()`.
- Linux BPF/BTF infrastructure provides `__bpf_kfunc`, `BTF_KFUNCS_START`, `BTF_ID_FLAGS`, `register_btf_kfunc_id_set()`, `register_bpf_struct_ops()`, kfunc verifier flags, and `struct bpf_prog_aux` fields used for struct-ops context filtering.
- Scheduler core and architecture/cpufreq APIs provide `this_rq()`, `cpu_rq()`, rq locking, `update_rq_clock()`, `arch_scale_cpu_capacity()`, `arch_scale_freq_capacity()`, `cpufreq_update_util()`, and `sched_clock_cpu()`.
- Cgroup support is conditional on `CONFIG_CGROUP_SCHED`; extended cgroup op entries in the kfunc allow table are conditional on `CONFIG_EXT_GROUP_SCHED`.

## Risks And Invariants

- `bpf_iter_scx_dsq_new()` relies on the kernel-private iterator structure fitting inside and matching the alignment of the BPF-visible iterator object. The compile-time assertions are the visible guard for this ABI.
- Iterator cleanup must remain idempotent for failed `new()` calls; clearing `kit->dsq` before all validation is essential because BPF iterator callbacks are still invoked after errors.
- DSQ iterator and destroy operations synchronize cursor list mutation with `dsq->lock`. The lockless peek helper intentionally does not provide this guarantee.
- `scx_bpf_dsq_peek()` reports built-in DSQ and missing-DSQ use as SCX scheduler errors, not just ordinary `NULL` misses. BPF callers must treat `NULL` as both "empty" and "error" as documented.
- `scx_bpf_dsq_reenq()` depends on `find_dsq_for_dispatch()` and `schedule_dsq_reenq()` handling unsupported DSQ IDs or `NULL` DSQs correctly; the chunk does not locally check the returned DSQ pointer.
- The formatted string helpers run in sensitive scheduler paths. `__bstr_format()` validates vararg size and uses nofault copying, but bad format strings or pointers still turn into scheduler errors and may initiate exit paths.
- `scx_bpf_dump_bstr()` is tied to global `scx_dump_data` state and the dump CPU. Calling from the wrong context is fatal to the BPF scheduler via `scx_error()`.
- `scx_bpf_cpuperf_set()` protects against ABBA deadlocks by rejecting a remote target when an rq lock is already held. Any future change to SCX locked-rq tracking must preserve this invariant.
- `scx_bpf_get_possible_cpumask()` and `scx_bpf_get_online_cpumask()` expose global masks with synthetic acquire/release semantics; `scx_bpf_put_cpumask()` must remain paired with BTF `KF_RELEASE` even though it does no runtime release.
- `scx_bpf_cpu_rq()` returns a raw rq pointer and is explicitly deprecated because remote rq fields can be unsafe. The warning is stored per scheduler and is not synchronized beyond the simple boolean write.
- `scx_bpf_now()` only promises monotonic non-decreasing behavior on the same CPU; cross-CPU comparisons can go backward.
- `scx_bpf_events()` intentionally supports ABI skew by copying only the smaller of the BPF-provided size and kernel struct size. New fields not listed in `scx_read_events()` will silently remain absent from aggregation until that helper is updated.
- `scx_kfunc_context_filter()` indexes `scx_kf_allow_flags[]` by a struct member offset-derived index. Correctness depends on `struct sched_ext_ops` callback layout matching `SCX_OP_IDX()`/`SCX_MOFF_IDX()` assumptions and the allow table covering every op that should expose context-sensitive kfuncs.
- `scx_init()` has no cleanup for registrations completed before a later init failure within this visible chunk. Whether initcall failure after partial global registration is acceptable or cleaned elsewhere is not visible here.

## Unresolved Cross-Chunk References

- The beginning of the `bpf_iter_scx_dsq_new()` kernel-doc comment and all preceding kfuncs in the "any" set, including `scx_bpf_task_set_slice()`, `scx_bpf_task_set_dsq_vtime()`, `scx_bpf_kick_cpu()`, `scx_bpf_dsq_nr_queued()`, and `scx_bpf_destroy_dsq()`, are outside this range.
- DSQ internals, including user DSQ lookup, built-in DSQ resolution, cursor list traversal, cursor-loss handling, and asynchronous re-enqueue implementation, are defined earlier in `ext.c`.
- The older `scx_bpf_reenqueue_local()` kfunc is defined earlier and registered in the CPU-release kfunc set; this chunk only exposes the newer `___v2` wrapper in the "any" set.
- `scx_kfunc_ids_unlocked`, `scx_kfunc_ids_select_cpu`, `scx_kfunc_ids_enqueue_dispatch`, `scx_kfunc_ids_dispatch`, and `scx_kfunc_ids_cpu_release` are defined before this chunk. `scx_kfunc_ids_idle` and its select-CPU companion are defined in `ext_idle.c`.
- `ops_dump_flush()`, `dump_line()`, and the broader dump call chain decide how accumulated BPF dump text is emitted and are outside this chunk.
- `scx_read_events()` lists event fields but not their production sites; event increments and sysfs/dump consumers are in earlier scheduling, bypass, and debug code.
- `register_btf_kfunc_id_set()` and `register_bpf_struct_ops()` behavior, including duplicate registration, filter deduplication, and verifier re-check sequencing, lives in the BPF core outside this file.
- The sysfs attribute definitions behind `scx_global_attr_group` and PM handling behind `scx_pm_notifier` are earlier in `ext.c`; this chunk only wires them into init.

