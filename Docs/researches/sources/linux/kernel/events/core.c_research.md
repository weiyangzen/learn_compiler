# Research: sources/linux/kernel/events/core.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_89851d0938b3_0001: lines 1-10415
- chunk_91b879cbac11_0002: lines 10416-15411

## Synthesized Findings

### chunk_89851d0938b3_0001 lines 1-10415

# Chunk Research: chunk_89851d0938b3_0001

Source path: `sources/linux/kernel/events/core.c`
Line range: 1-10415

## Scope

This chunk covers the beginning and most of the core implementation of Linux perf events. It includes remote execution helpers, context locking and time accounting, PMU/event group scheduling, event installation/removal/enabling/disabling, read/ioctl/mmap file operations, ring-buffer attachment, guest and mediated vPMU hooks, sample preparation/output, and many side-band record emitters through the beginning of text-poke event support. The file continues after this chunk, so later event record implementation, event creation/syscall validation, PMU registration, CPU hotplug, inheritance, and initialization details are cross-chunk dependencies.

## APIs And Entry Points

- Remote execution helpers: `task_function_call()`, `cpu_function_call()`, `event_function_call()`, and `event_function_local()` route operations to the CPU that owns a task or event context. These are the backbone for mutating active events without racing scheduler movement.
- Context and PMU control: `perf_cpu_task_ctx()`, `perf_pmu_disable()`, `perf_pmu_enable()`, `perf_pmu_resched()`, and the internal `ctx_sched_in()` / `ctx_sched_out()` family program or unprogram events on PMUs.
- Event lifecycle exports: `perf_event_enable()`, `perf_event_disable()`, `perf_event_disable_local()`, `perf_event_disable_inatomic()`, `perf_event_refresh()`, `perf_event_period()`, `perf_event_pause()`, `perf_event_release_kernel()`, and `perf_event_read_value()` expose kernel-facing control over perf events.
- Scheduler hooks: `__perf_event_task_sched_out()`, `__perf_event_task_sched_in()`, `perf_event_task_tick()`, `perf_sched_cb_inc()`, and `perf_sched_cb_dec()` connect perf to context switches, ticks, frequency adjustment, throttling, and PMU-specific scheduling callbacks.
- Exec/fork/mm hooks: `perf_event_exec()`, `perf_event_fork()`, `perf_event_comm()`, `perf_event_namespaces()`, and `perf_event_mmap()` emit side-band records and maintain address filters.
- Ring buffer and file operations: `perf_fops` implements `.release`, `.read`, `.poll`, `.unlocked_ioctl`, compat ioctl, `.mmap`, and `.fasync`; `ring_buffer_get()`, `ring_buffer_put()`, `perf_event_wakeup()`, and `perf_mmap()` manage userspace output buffers.
- Sample APIs: `perf_prepare_sample()`, `perf_prepare_header()`, `perf_output_sample()`, `perf_event_output()`, `perf_event_output_forward()`, and `perf_event_output_backward()` build and emit `PERF_RECORD_SAMPLE` payloads.
- Guest/KVM-facing APIs: under mediated guest PMU support, `perf_create_mediated_pmu()`, `perf_release_mediated_pmu()`, `perf_load_guest_context()`, and `perf_put_guest_context()` coordinate host/guest PMU ownership. Under guest perf support, `perf_register_guest_info_callbacks()` and `perf_unregister_guest_info_callbacks()` install static-call-backed guest helpers.
- Side-band emitters in this chunk include read, task fork/exit, comm, namespaces, cgroup, mmap, AUX, lost samples, context switch, throttle/unthrottle, ksymbol, BPF, and deferred callchain records. The text-poke emitter begins at the end of the chunk but is incomplete here.

## Control Flow

Event mutation is carefully redirected to the owning execution context. Public paths lock `perf_event_context::mutex`, then use `event_function_call()` to either send an IPI to the event CPU/task or fall back to a locked inactive context. The callback runs with interrupts disabled and `perf_ctx_lock()` held over the CPU context and optional task context. This pattern is used for removal, enable/disable, period changes, and other operations that must serialize with scheduling.

Event installation starts by assigning the event's context with a release store in `perf_install_in_context()`. Disabled events can be attached directly when the context already has events, but active or first events use `__perf_install_in_context()` on the target CPU/task. That path locks CPU/task contexts, adds the event with `add_event_to_ctx()`, and calls `ctx_resched()` when hardware needs to be reprogrammed.

Scheduling is priority ordered: CPU pinned, task pinned, CPU flexible, task flexible. `ctx_resched()` schedules out affected groups, then calls `perf_event_sched_in()` to schedule pinned groups before flexible groups across CPU and task contexts. `visit_groups_merge()` merges per-CPU, any-CPU, and cgroup-filtered group trees in `group_index` order, so scheduling sees a single ordered stream per PMU.

Group scheduling is transactional at the PMU level. `group_sched_in()` starts a PMU transaction, schedules the leader and siblings, and rolls back partial groups on failure. `group_can_go_on()` enforces software-only, exclusive, and hardware availability constraints. Failed pinned groups become `PERF_EVENT_STATE_ERROR` and trigger wakeups; failed flexible groups mark `rotate_necessary` and start the PMU mux hrtimer.

Context switching takes a fast path for equivalent cloned task contexts. `perf_event_context_sched_out()` can swap `task->perf_event_ctxp` pointers between parent/child-equivalent contexts when generations match, no pinning is present, and no no-switch-fast constraints exist. Otherwise it disables PMUs, invokes scheduler callbacks, and schedules out all task events. `perf_event_context_sched_in()` schedules the incoming task context and may temporarily schedule out CPU flexible events when task pinned events need priority.

Reads have several paths. `perf_event_read_local()` is NMI-safe for local non-inherited events and avoids cross-CPU calls. Normal reads use `perf_event_read()` to IPI active events or update inactive event time under the context lock. File `.read` chooses `perf_read_group()` or `perf_read_one()` based on `PERF_FORMAT_GROUP`, and exported `perf_event_read_value()` also aggregates children under `child_mutex`.

Mmap setup uses `perf_mmap()` under `event->mmap_mutex`, validates shared mapping size and inherited task restrictions, and maps either the main ring buffer (`perf_mmap_rb()`) or AUX area (`perf_mmap_aux()`). It charges locked memory against perf/user limits and RLIMIT_MEMLOCK, sets `VM_DONTCOPY|VM_DONTEXPAND|VM_DONTDUMP`, attaches vmops, maps ring pages, and unwinds accounting and ring-buffer attachment on failure.

Sample emission starts from `__perf_event_output()`: it holds RCU, prepares sample data, prepares a header, reserves output space with the chosen begin function, writes ordered sample fields in `perf_output_sample()`, and ends output. Sample preparation populates dependent fields such as IP, callchain, raw placeholder, branch stack, user/intr regs, user stack, physical address, cgroup ID, page sizes, and inline AUX samples.

Side-band events use the shared `perf_iterate_sb()` traversal. CPU-wide side-band events are held in per-CPU `pmu_sb_events`; task events are found through the current task context. Each record family builds a compact stack-local event structure, calls `perf_event_header__init_id()` when `sample_id_all` applies, reserves ring-buffer space, writes the fixed and variable payload, emits sample ID trailer fields, and restores header size/type after per-event expansion.

## State And Data Structures

- `perf_cpu_context` is per-CPU and owns the CPU context, current task context pointer, cgroup pointer, scheduling heap storage, and per-PMU CPU contexts reached through each PMU.
- `perf_event_context` owns event groups, event list, PMU-context list, locks, active flags, generation, pin count, task pointer, time accounting, cgroup counters, and no-switch-fast counters.
- `perf_event_pmu_context` binds a context to one PMU, tracks active pinned/flexible lists, refcount, cgroup and frequency counts, and mux rotation state.
- Event states use `PERF_EVENT_STATE_*` values with effective state adjusted by group leaders. Time accounting is state-driven: enabled/running time increments only when state is inactive/active, and group leader OFF state suppresses sibling effective state.
- `ctx->is_active` uses `EVENT_*` flags (`EVENT_FLEXIBLE`, `EVENT_PINNED`, `EVENT_TIME`, `EVENT_FROZEN`, `EVENT_CPU`, `EVENT_CGROUP`, `EVENT_GUEST`) to track active scheduling classes and time validity. `EVENT_FROZEN` preserves time during multi-step mutations until `perf_ctx_unlock()`.
- Pinned and flexible groups are red-black trees ordered by CPU, PMU, optional cgroup, and insertion `group_index`. Rotation deletes and reinserts flexible groups to move them to the tail.
- Static counters such as `nr_mmap_events`, `nr_comm_events`, `nr_task_events`, `nr_switch_events`, `nr_ksymbol_events`, `nr_bpf_events`, `nr_cgroup_events`, `nr_text_poke_events`, and `nr_build_id_events` gate expensive scheduler/mm/side-band hooks.
- Sysctls in this chunk configure paranoid mode, mlock budget, sample rate, and CPU time budget. `perf_sample_event_took()` dynamically lowers the sample rate when interrupt handling exceeds the allowed moving average.
- Ring-buffer state is attached through `event->rb`, `rb->event_list`, mmap and AUX mmap refcounts, `rb->poll`, wakeup counters, `aux_in_sampling`, and `aux_in_pause_resume`.
- Address filters live behind `perf_event_addr_filters(event)` with filter ranges and generation counters. VM mapping changes adjust ranges and restart active events so PMU callbacks can sync filters on next schedule-in.
- Mediated guest PMU state uses per-CPU `guest_ctx_loaded` plus global atomics for include-guest events and mediated PMU VM counts.

## Dependencies

This chunk depends on perf public/internal definitions from `linux/perf_event.h` and `kernel/events/internal.h`, including `struct perf_event`, `struct pmu`, `struct perf_buffer`, event states, sample formats, output helpers, and PMU callback contracts.

Scheduler and CPU dependencies include `task_curr()`, task context pointers, `smp_call_function_single()`, irq/preempt primitives, hrtimers, tick dependencies, CPU topology masks, and per-CPU storage. Correctness relies on scheduler hooks invoking `__perf_event_task_sched_out()` and `__perf_event_task_sched_in()` with interrupts disabled.

Memory-management dependencies include VMA flags, `mmap` vmops, page-table walking, GUP-fast, RLIMIT and pinned/locked VM accounting, `d_path()`, inode/device metadata, hugetlb checks, and `build_id_parse_nofault()`.

Cgroup dependencies are conditional on `CONFIG_CGROUP_PERF`, including `perf_cgroup_from_task()`, css lifetime management, cgroup IDs, recursive ancestor matching, and per-cgroup per-CPU time storage.

BPF, ksymbol, namespace, KVM/guest, hardware breakpoint, user unwind, security, and fasync/poll subsystems are integrated through conditional code and external helpers. PMU drivers must provide callbacks such as `add`, `del`, `start`, `stop`, `read`, `start_txn`, `commit_txn`, `cancel_txn`, `event_idx`, `snapshot_aux`, `addr_filters_sync`, `sched_task`, and optional mapping/filter hooks.

## Risks And Invariants

- Lock ordering is central: task `perf_event_mutex`, context `mutex`, child mutex, context raw spinlock, mmap mutex, AUX mutex, and PMU/hotplug locks have documented nesting. Violating this can deadlock with scheduler, exit, fork, or event migration paths.
- Event context migration requires `perf_event_ctx_lock()` retry logic because `event->ctx` can change while waiting for a mutex. Accessors that skip this are only valid under stricter kernel-user assumptions.
- `ctx->is_active` and time offsets use release/acquire-style barriers. Missing barriers can make readers observe active state with stale timestamps or `oncpu` values.
- Scheduler fast context swapping is only valid for equivalent cloned contexts with stable generation and no pinning or no-switch-fast events. Inherited events with `PERF_SAMPLE_READ` deliberately block the fast path.
- Group scheduling must be all-or-nothing. Partial group failure is rolled back manually; new PMU callbacks or group capability changes must preserve transaction semantics.
- Ring-buffer reassignment races with AUX output and mmap close. `ring_buffer_attach()` stops AUX events before swapping `event->rb`, uses RCU list deletion/attachment, and may synthesize wakeups that would otherwise be missed.
- Sample output often runs in IRQ/NMI-sensitive contexts. Code avoids sleeping locks, uses precomputed or lockless time snapshots, and includes overflow checks around 16-bit record sizes.
- Dynamic interrupt throttling can reduce global sample rate. Disabling CPU-time throttling through sysctl is explicitly warned as potentially hanging the system.
- Side-band record strings are manually aligned and zero padded before output. Failure to preserve padding can leak stack or heap data to userspace.
- Cgroup time accounting recursively updates ancestor cgroups and uses active flags with store-release semantics. Guest transitions must not incorrectly stop total time for vPMU cases.
- Mediated PMU accounting prevents include-guest perf events from coexisting with mediated PMU VMs. Races are serialized by `perf_mediated_pmu_mutex` and atomics.

## Unresolved Cross-Chunk References

- The requested range ends at the declaration of `struct perf_text_poke_event`; the matching output function, public text-poke emitter, and subsequent record families continue after line 10415.
- Event allocation, `perf_event_open` syscall validation, PMU lookup/registration, attribute copying, security checks, BPF/filter attachment, address-filter parsing, and event accounting increments are referenced but not fully visible in this chunk.
- Inheritance and task-exit cleanup are only partially visible through release/removal helpers and scheduler fast-path comments. The full fork/exit event cloning and cleanup machinery likely appears later in this file.
- PMU registration and CPU hotplug behavior are represented by globals and callbacks but not completed here; later chunks must explain how `pmus`, `pmus_srcu`, online masks, and per-CPU PMU contexts are initialized and migrated.
- Output helper implementations such as `perf_output_begin()`, `perf_output_end()`, `__output_copy()`, ring-buffer allocation/free, and AUX buffer internals are external to this chunk or defined elsewhere.
- Several weak or arch hooks (`arch_perf_update_userpage()`, `perf_arch_misc_flags()`, `perf_arch_instruction_pointer()`, page-size helpers, guest callbacks) need architecture-specific chunks to fully describe behavior.


### chunk_91b879cbac11_0002 lines 10416-15411

# Chunk Research: chunk_91b879cbac11_0002

Source: `sources/linux/kernel/events/core.c`
Line range: 10416-15411

## Scope Summary

This chunk contains the latter half of Linux perf core event handling. It covers sideband record emission for text pokes, instruction trace, and AUX output IDs; generic overflow and BPF overflow handling; software, tracepoint, kprobe, uprobe, breakpoint, CPU-clock, and task-clock PMU implementations; address and trace filters; PMU sysfs registration/unregistration; perf event allocation and `perf_event_open`; kernel counter creation; PMU context migration; task exit and fork inheritance; CPU hotplug/reboot perf teardown; global perf initialization; sysfs init; and the visible start of `CONFIG_CGROUP_PERF` integration.

## APIs And Entry Points

- `perf_event_text_poke()` emits `PERF_RECORD_TEXT_POKE` sideband records to sideband consumers when `nr_text_poke_events` is nonzero. It uses `perf_iterate_sb()` and per-event filtering via `event->attr.text_poke`.
- `perf_event_itrace_started()`, `perf_log_itrace_start()`, and `perf_report_aux_output_id()` maintain and emit instruction-trace/AUX metadata records. `perf_report_aux_output_id()` is exported GPL.
- `perf_event_account_interrupt()` wraps `__perf_event_account_interrupt()` and participates in throttling and frequency-period adjustment.
- `perf_event_overflow()` is the hardware-PMI overflow entry point. It asserts interrupts are disabled and delegates to `__perf_event_overflow()`.
- Software event API includes `perf_swevent_get_recursion_context()`, `perf_swevent_put_recursion_context()`, `___perf_sw_event()`, and `__perf_sw_event()`. The recursion context getter is exported GPL.
- Tracepoint API includes `perf_trace_run_bpf_submit()` and `perf_tp_event()`, both exported GPL when event tracing is enabled.
- BPF attachment APIs include `perf_event_set_bpf_prog()` and `perf_event_free_bpf_prog()`. Non-tracing events attach BPF through overflow handlers; tracing events attach through trace/kprobe/uprobe machinery.
- Hardware breakpoint delivery is exposed through `perf_bp_event()` when `CONFIG_HAVE_HW_BREAKPOINT` is set.
- Filter APIs include `perf_event_set_filter()` for tracepoint filters or address filters, and internal parser/application helpers for address filters.
- PMU registration API includes exported `perf_pmu_register()` and `perf_pmu_unregister()`. `perf_event_sysfs_show()` is also exported GPL for PMU sysfs event attributes.
- User-facing event creation is `SYSCALL_DEFINE5(perf_event_open, ...)`. Kernel-facing creation is exported `perf_event_create_kernel_counter()`.
- Lifecycle APIs include `perf_event_exit_task()`, `perf_event_free_task()`, `perf_event_delayed_put()`, `perf_event_get()`, `perf_get_event()`, `perf_event_attrs()`, `perf_allow_kernel()`, `perf_event_init_task()`, `perf_event_init_cpu()`, `perf_event_exit_cpu()`, and `perf_event_init()`.
- `perf_pmu_migrate_context()` is exported GPL and migrates per-CPU PMU events from one CPU context to another.
- With `CONFIG_CGROUP_PERF`, the chunk defines `perf_event_cgrp_subsys` callbacks for perf cgroup allocation, free, online, and task attach.

## Control Flow

- Text-poke sideband flow checks a global counter, builds a packed record with aligned old/new byte payloads, initializes ID sample metadata, opens a perf output handle, copies fixed and variable payloads, appends optional padding and ID sample data, and closes the output.
- Overflow flow starts in `perf_event_overflow()` or software hrtimers and funnels into `__perf_event_overflow()`. It skips non-sampling counters, accounts interrupt throttling, optionally pauses AUX output, runs attached BPF overflow programs, enforces `event_limit`, schedules `sigtrap` task work when requested, invokes the configured overflow handler, queues async wakeups, and optionally resumes AUX output.
- Software event flow uses a per-CPU `swevent_htable` keyed by `(type, event_id)`. Producers disable preemption, acquire recursion context, initialize sample data, RCU-walk the matching hlist, filter by type/config/exclude flags, add counts, and trigger sampling overflow when period accounting crosses threshold.
- Software PMU scheduling flow allocates per-CPU hlist storage lazily with reference counts. `perf_swevent_init()` rejects branch sampling, forwards CPU/task clock software IDs to their dedicated PMUs by rewriting `attr.type`, increments static keys for real software IDs, and installs `sw_perf_event_destroy()` for root events.
- Tracepoint flow initializes events through `perf_trace_init()`, filters raw records through ftrace predicates, sends samples to all matching events in the tracepoint hlist, and optionally also targets a different task context by locking `task->perf_event_ctxp` and iterating its pinned and flexible tracepoint groups. BPF trace programs may short-circuit submission before perf delivery.
- Kprobe/uprobe PMU init validates PMU type, privilege, no branch stack, retprobe/ref-counter config, and delegates to `perf_kprobe_init()` or `perf_uprobe_init()`.
- Address-filter flow parses comma/space/newline separated action/source tokens into a temporary list, validates kernel vs file sources, resolves file paths with `kern_path()`, validates with PMU `addr_filters_validate()`, splices new filters under `addr_filters.lock`, frees old paths, and reapplies ranges to children by scanning VMAs under `mmap_read_lock()`.
- CPU-clock and task-clock PMUs update `event->count` by diffing `hw.prev_count` against `local_clock()` or context time. Sampling uses a pinned hard hrtimer whose callback reads the event, prepares data, checks exclude/idle rules, calls overflow handling, and forwards the timer by at least 10 microseconds.
- PMU registration flow takes `pmus_lock`, allocates a type ID, optionally creates a sysfs device, allocates one `perf_cpu_pmu_context *` per possible CPU, initializes transaction/default callbacks, event lists, and finally swaps the PMU into `pmu_idr` and `pmus` under RCU visibility. Unregistration removes ID/list visibility, synchronizes SRCU and RCU against creation/readers, optionally refuses removal when `event_unmapped` prevents forced detach, detaches all live events, and frees PMU resources.
- `perf_init_event()` resolves an event PMU by trying the parent PMU first, decoding extended hardware/cache types, direct `pmu_idr` lookup, and finally walking all PMUs. `perf_try_init_event()` pins the module, sets `event->pmu`, runs `pmu->event_init()`, validates extended register/exclude capability/scope cpumask constraints, and cleans up on failure.
- `perf_event_alloc()` constructs the `perf_event`, initializes lists/locks/refcounts/owner-independent fields, inherits clock/BPF/overflow handler from parent when needed, sets sample periods, rejects unsupported inherited sample-read combinations, initializes the PMU, attaches task data, validates uncore/cgroup/AUX options, connects cgroup state, initializes exclusivity, allocates/clones address-filter ranges, allocates callchain buffers, runs security and mediated-PMU accounting, accounts global event counters, and adds the event to the PMU event list.
- `perf_event_open` flow is: validate flags and copy attributes; run security/paranoid/lockdown checks; handle cgroup mode and fd allocation; enter `pmus_srcu`; resolve group fd and target task; allocate event; validate sampling interrupt capability and optional clock ID; lock target credentials with `exec_update_lock`; find and lock the perf context; validate online CPU, group hierarchy/clock/CPU/context/exclusive/pinned/PMU compatibility; obtain `pmu_ctx`; set output redirection; validate sample size and AUX pairing; ensure exclusive installability; create anon inode file; optionally move a pure software group to hardware context; precalculate header sizes; install event into context; add owner list entry; install fd. Error paths unwind `pmu_ctx`, context pinning, task lock/reference, event reference, and unused fd.
- `perf_event_create_kernel_counter()` mirrors event allocation and context install without grouping, output fd, user owner, or AUX output/action support. It marks `event->owner = TASK_TOMBSTONE`.
- PMU context migration removes matching per-CPU events and siblings from source pinned/flexible groups, drops their PMU context references, RCU-quiesces, then installs siblings before leaders on the destination context.
- Task exit flow removes user-owned events from the owner's list with release ordering, pins and tombstones the task context, schedules out events, emits task exit sideband records before freeing children, syncs inherited child counts into parent events, wakes pollers, and optionally waits during fork-failure cleanup until references drop enough to avoid UAF on the never-lived task.
- Fork inheritance flow walks parent pinned and flexible groups, suppresses non-inheritable or disallowed `sigtrap` events, lazily allocates the child context, clones events with parent references under `child_mutex`, copies frequency periods and handlers, links into child context and parent child list, preserves AUX child pairing, and marks cloned contexts when all inherited events succeeded.
- CPU hotplug/reboot flow maintains perf online masks per PMU scope, migrates scoped PMU contexts to another CPU in the same topology scope where possible, removes remaining CPU events on outgoing CPUs, lazily allocates software event hlist storage on incoming CPUs, and marks per-CPU contexts online/offline under context mutexes.
- Global init initializes IDR/SRCU/per-CPU contexts/masks, registers software and clock PMUs plus trace/probe PMUs, initializes the boot CPU, registers reboot notifier, initializes hardware breakpoint support, creates the perf event cache, and asserts mmap-page ABI layout. A later `device_initcall` registers the PMU bus and allocates sysfs devices for already-registered PMUs.

## State And Data Structures

- Per-event state touched here includes `event->attr`, `event->hw` period/interrupt/hrtimer fields, `event->count`, `event->state`, `event->pending_*`, `event->overflow_handler`, `event->prog`, `event->bpf_cookie`, `event->clock`, `event->pmu`, `event->pmu_ctx`, `event->ctx`, `event->child_list`, `event->owner`, `event->addr_filters`, and AUX relationships.
- Per-CPU state includes `swevent_htable`, `__perf_regs`, `nop_txn_flags`, `perf_cpu_context`, `pmu_sb_events`, `sched_cb_list`, and perf online topology masks.
- Global/event accounting state includes `pmu_idr`, `pmus`, `pmus_lock`, `pmus_srcu`, `pmu_bus_running`, `nr_*_events` counters, `perf_sched_count`, `perf_sched_events` static key, `perf_swevent_enabled[]` static keys, and PMU sysfs device state.
- PMU state includes type ID, name, scope, capabilities, sysfs device/attributes, per-CPU PMU contexts, transaction callbacks, event callbacks, `events` list protected by `events_lock`, and optional address-filter capabilities.
- Address-filter state includes parent-level filter lists, file path references, number of file filters, generation counter, and per-event `addr_filter_ranges`.
- Task/context state includes `task->perf_event_ctxp`, `task->perf_event_mutex`, `task->perf_event_list`, `task->perf_recursion`, context lists/groups, `ctx->mutex`, `ctx->lock`, `ctx->task`, clone parent metadata, and per-task perf cgroup data.

## Dependencies And Integration Points

- Depends heavily on earlier/later perf core helpers not defined in this chunk, including context pinning/locking/install/removal, group iteration macros, ring-buffer output, sample preparation, AUX helpers, event freeing/unaccounting, exclusive/mediated PMU helpers, sideband iteration, cgroup connection, and security hooks.
- Integrates with BPF (`bpf_prog`, `bpf_prog_run`, `perf_event_attach_bpf_prog`, trace-call BPF), ftrace/tracepoints (`perf_trace_init`, filters, raw records), kprobes/uprobes, hardware breakpoints, hrtimers, RCU/SRCU, task work, irq work, cpuhotplug/reboot notifiers, sysfs/device core, IDR, cgroups, lockdown/security modules, ptrace permissions, namespaces, pid/task references, VMA/path lookup, topology cpumasks, tick/nohz dependencies, and kernel module refcounts.
- PMU sysfs exposes `type`, `perf_event_mux_interval_ms`, optional `nr_addr_filters`, and optional topology `cpumask`; changing mux interval updates all online CPU PMU contexts by remote CPU function calls.
- `perf_event_open` integrates file descriptors and anon inode files with event lifetime; file operations and release logic are outside this chunk but are critical consumers of the installed `perf_event`.

## Risks And Edge Cases

- Locking order and lifetime are high risk. This chunk mixes `ctx->mutex`, `ctx->lock`, `pmus_lock`, PMU `events_lock`, `event->mmap_mutex`, `child_mutex`, RCU, SRCU, task `exec_update_lock`, and irq/preempt-disabled contexts. Several comments document races against exec, PMU unregister, perf mmap close, release, and task exit.
- `sigtrap` overflow handling schedules task work from NMI or resume context and relies on `pending_work` ID hashing to detect unexpected repeated kernel overflows. Wrong ordering can lose signals, warn spuriously, or leak references.
- BPF attachment has strict type/context constraints. Precise-IP perf event programs that call stack helpers require full callchain sampling; tracing/kprobe/uprobe programs must match trace event type and context offset limits. Misclassification risks verifier/security bypasses or crashes.
- Software event overflow accounting intentionally bounds repeated overflow processing with `MAX_INTERRUPTS` and throttling. Period arithmetic uses signed `period_left`; mistakes can under-sample, over-sample, or spin on software events.
- Address-filter parsing mutates token buffers, maintains path references, and increments `nr_file_filters` during parse. Failure paths must free temporary filters and reset file-filter count; successful replacement must avoid racing children and mmap updates.
- Output redirection rejects cross-CPU, cross-task, mixed-clock, mixed-direction, and incompatible AUX buffers. It must serialize with active mmap state to avoid ring-buffer lifetime bugs.
- `perf_pmu_unregister()` cannot force-detach PMUs using `event_unmapped` while events remain, and must synchronize both SRCU and RCU because PMU lookup paths use both. Incorrect sequencing could create events on a disappearing PMU or produce UAF through `event->pmu`.
- Group movement in `perf_event_open` removes an existing pure software group from one PMU context and reinstalls siblings before leaders in the target hardware context. The order is delicate because leaders can install siblings through group lists.
- Task exit/fork failure handles never-lived tasks and inherited children. The code explicitly waits for references during fork cleanup to avoid `_free_event()` dropping `event->hw.target` after the task has been freed.
- CPU hotplug migration depends on topology masks and PMU scope. If no target CPU exists for a scoped PMU, outgoing CPU events are removed rather than migrated.
- Permissions are layered: perf paranoid, `perfmon_capable()`, ptrace access, `CAP_KILL` for `sigtrap`, lockdown for interrupt register samples, `CAP_SYS_ADMIN` for uprobes, and kernel sampling checks. Missing one check changes observable kernel data exposure.

## Unresolved Cross-Chunk References

- Event free/unaccount paths are referenced through `__free_event`, `free_event()`, `put_event()`, `put_ctx()`, `put_pmu_ctx()`, and `_free_event()` comments, but their definitions and full ordering are outside this chunk.
- Core context operations such as `find_get_context()`, `perf_install_in_context()`, `perf_remove_from_context()`, `add_event_to_ctx()`, `ctx_sched_out()`, `task_ctx_sched_out()`, `perf_unpin_context()`, `perf_pin_task_context()`, `unclone_ctx()`, and event group iteration macros are used extensively but defined outside the range.
- Ring-buffer and mmap lifetime details for `perf_output_begin/end`, `ring_buffer_get/put/attach`, `perf_mmap_close()`, `perf_fops`, and `perf_event_validate_size()` are outside this chunk.
- AUX event implementation details for `perf_event_aux_pause()`, `perf_need_aux_event()`, `perf_get_aux_event()`, AUX output ring-buffer behavior, and AUX action validation are outside this range.
- Security, cgroup, mediated PMU, exclusive event, and perf context data helpers are called but not defined here: `security_perf_event_open/alloc`, `security_locked_down`, `perf_cgroup_connect`, `perf_cgroup_switch`, `attach_perf_ctx_data`, `detach_task_ctx_data`, `exclusive_event_*`, and `mediated_pmu_account_event()`.
- PMU-specific `event_init`, trace/kprobe/uprobe init/destroy, hardware breakpoint initialization, architecture register validation, and topology helpers are external integration points.
- The chunk ends at `DEFINE_STATIC_CALL_RET0(perf_snapshot_branch_stack, ...)`; any following static-call users or final file epilogue are outside this report.

