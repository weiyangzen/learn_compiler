# Research: sources/linux/kernel/trace/bpf_trace.c

## Purpose

`bpf_trace.c` is the kernel tracing-side implementation for BPF program execution, helper availability, tracepoint/perf-event attachment, raw tracepoint dispatch, and multi-kprobe/multi-uprobe BPF links. It bridges BPF program types (`KPROBE`, `TRACEPOINT`, `RAW_TRACEPOINT`, `TRACING`, `PERF_EVENT`) with tracepoint, ftrace/fprobe, perf, kprobe, uprobe, BTF, and module infrastructure.

## Important APIs/Data Structures

- `trace_call_bpf(struct trace_event_call *call, void *ctx)` runs a trace event's BPF program array under RCU and per-CPU recursion protection.
- Helper implementations/prototypes include probe reads/writes, trace printk/vprintk, seq output, BTF formatting, perf event reads/output, current task access, task pt_regs access, signal helpers, d_path, function IP/argument/return helpers, branch snapshots, and dynptr copy/read kfuncs.
- Verifier/program ops exported by this file include `kprobe_verifier_ops`, `tracepoint_verifier_ops`, `raw_tracepoint_verifier_ops`, `tracing_verifier_ops`, `raw_tracepoint_writable_verifier_ops`, and `perf_event_verifier_ops`.
- `bpf_event_mutex` protects perf trace event BPF program array attachment and detach.
- `struct bpf_trace_module` tracks modules that expose BPF raw tracepoint maps.
- `struct bpf_kprobe_multi_link`, `struct bpf_kprobe_multi_run_ctx`, `struct bpf_uprobe_multi_link`, `struct bpf_uprobe`, and `struct bpf_uprobe_multi_run_ctx` back BPF link-based multi-attach paths.
- `struct bpf_session_run_ctx` carries session kfunc state (`is_return` and per-entry data pointer) for kprobe/uprobe/session tracing programs.

## Control Flow

- Trace event execution starts with `trace_call_bpf()`: it rejects nested BPF execution on the same CPU, RCU-dereferences the event program array, runs it with `bpf_prog_run_array()`, and decrements the active counter.
- Helper selection flows through per-program-type `*_prog_func_proto()` functions. Kprobe, tracepoint, raw tracepoint, tracing, and perf-event programs each receive different helper wrappers and context access checks.
- Perf event attachment uses `perf_event_attach_bpf_prog()` to validate kprobe override constraints, clone/update a trace event `prog_array`, set `event->prog` and cookie, and publish the new array with RCU. Detach reverses this and waits for tasks-trace RCU before putting the program.
- Raw tracepoint attach uses `bpf_get_raw_tracepoint()`, `bpf_probe_register()`, and generated `bpf_trace_run1` through `bpf_trace_run12` wrappers. Dispatch sets a `bpf_trace_run_ctx`, applies recursion checks, and runs the BPF program with raw argument arrays.
- Multi-kprobe attach validates flags, attach type, sleepability, writable context, address/symbol sources, optional cookies, error-injection eligibility for override, module references, and then registers an embedded `struct fprobe`. fprobe entry/exit handlers run BPF with ftrace-derived registers and session state.
- Multi-uprobe attach resolves the user path, optional PID filter, offsets, ref-counter offsets, cookies, and uprobe consumers. Entry/return consumers run the BPF program under appropriate RCU flavor and migration disable.
- Init paths register signal irq_work per CPU, module notifier support for raw tracepoints, and BTF kfunc sets for session helpers.

## Dependencies

- BPF core: program arrays, verifier helpers, BPF maps, dynptrs, BPF links, BTF IDs, kfunc registration, run context, recursion counters.
- Tracing core: `trace_event_call`, tracepoints, raw tracepoint maps, trace event flags, trace kprobe/uprobe metadata.
- Perf: perf event arrays, `perf_event_output()`, `perf_sample_data`, branch stack data, perf event query APIs.
- Probe systems: kprobes, uprobes, fprobe/ftrace, error injection list checks, ftrace symbol lookup.
- Kernel subsystems: modules, path lookup, signals/irq_work, RCU/tasks-trace RCU, credentials, lockdown checks, per-CPU storage, user memory access.

## Integration Points

- Exports raw tracepoint runner symbols `bpf_trace_run1` through `bpf_trace_run12` for generated tracepoint call sites.
- Supplies verifier/prog ops consumed by BPF program type registration outside this file.
- Registers and unregisters BPF programs on `perf_event` trace events through event-level APIs.
- Integrates with fprobe via `register_fprobe_ips()` for BPF kprobe multi links and with uprobes via `uprobe_register()` for BPF uprobe multi links.
- Uses `bpf_trace.h` to define and emit the `bpf_trace_printk` trace event from BPF printk helpers.
- Tracks raw tracepoint definitions from built-in linker ranges and loadable modules.

## Risks

- Recursion and context mistakes are high risk: many helpers can run from normal, IRQ, NMI, ftrace, kprobe, and uprobe contexts, with separate per-CPU nesting limits.
- User memory helpers and `bpf_probe_write_user()` are gated by context, task state, lockdown, and access checks; weakening these checks can create security issues.
- Perf event output requires matching CPU-local `PERF_COUNT_SW_BPF_OUTPUT` events; incorrect CPU or map index handling returns errors and can drop output.
- Multi-attach paths must keep address-cookie ordering stable through sorting, hold module references for module text addresses, and release all resources on partial failure.
- RCU flavor selection matters: sleepable programs require tasks-trace or trace RCU where non-sleepable paths use normal RCU.
- BPF raw tracepoint module lookup must balance module references to avoid use-after-free or leaks.

## Test/Build Signals

- Build depends on feature macros such as `CONFIG_MODULES`, `CONFIG_FPROBE`, `CONFIG_UPROBES`, `CONFIG_BPF_KPROBE_OVERRIDE`, `CONFIG_DYNAMIC_FTRACE_WITH_ARGS`, `CONFIG_NET`, and architecture support for ftrace regs.
- Compile failures commonly surface as missing helper prototypes, BTF ID references, fprobe/uprobe APIs, or mismatched conditional stubs.
- Runtime validation should cover BPF selftests for tracing helpers, kprobe multi attach by address and symbol, uprobe multi attach with PID filtering, raw tracepoint attachment, perf event output/read helpers, attach cookies, and session kfuncs.
- Error-path tests should exercise over-limit attach counts, invalid flags, rejected sleepable kprobe multi programs, kprobe override on non-error-injectable functions, missing modules/symbols, and partial registration cleanup.
