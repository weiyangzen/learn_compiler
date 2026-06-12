# Research: sources/linux/kernel/trace/ftrace.c

## Purpose

`ftrace.c` is the central implementation of Linux function tracing. It manages `ftrace_ops` registration, dynamic call-site metadata, filter and notrace hashes, tracefs control files, function profiling, function graph filtering, direct-call ftrace, module call-site lifecycle, PID-based tracing filters, boot-time filters, and the `/proc/sys/kernel/ftrace_enabled` sysctl.

The file bridges generic tracing policy to architecture-specific code patching. It decides which function call sites should be converted between NOPs, normal ftrace calls, regs-saving calls, per-ops trampolines, call-ops, or direct calls, then invokes weak or arch-provided hooks such as `ftrace_make_call()`, `ftrace_make_nop()`, `ftrace_modify_call()`, `arch_ftrace_update_code()`, and `arch_ftrace_update_trampoline()`.

## Important APIs/Data Structures

- `struct ftrace_ops`: callback registration object. This file initializes ops, links them into `ftrace_ops_list`, saves `ops->saved_func`, updates `ops->func` for PID filtering, manages `ops->func_hash`, and uses flags such as `FTRACE_OPS_FL_ENABLED`, `FTRACE_OPS_FL_DYNAMIC`, `FTRACE_OPS_FL_SAVE_REGS`, `FTRACE_OPS_FL_DIRECT`, `FTRACE_OPS_FL_IPMODIFY`, `FTRACE_OPS_FL_PID`, `FTRACE_OPS_FL_SUBOP`, and trampoline-related flags.
- `global_ops`: the global tracing ops with PID support and, under dynamic ftrace, default empty filter and notrace hashes.
- `ftrace_ops_list`, `function_trace_op`, `ftrace_trace_function`: global dispatch state used by ftrace trampolines.
- `struct dyn_ftrace`: per-call-site record. This file stores records in `struct ftrace_page` groups and uses flags/refcounts to decide whether the site is enabled, regs-saving, direct, call-ops, modified, disabled, or trampoline-backed.
- `struct ftrace_hash` and `struct ftrace_func_entry`: address hash tables for filters, notrace filters, direct-call targets, and helper mappings.
- `struct ftrace_iterator`: seq_file iterator for tracefs views such as available functions, enabled functions, filter files, module filter cache entries, and function probes.
- `struct ftrace_func_probe`: per-trace-array function probe wrapper with an embedded `ftrace_ops`.
- `struct ftrace_func_mapper`: exported helper mapping instruction pointers to arbitrary data.
- `struct ftrace_graph_data`: function graph filter/notrace tracefs state.
- `struct ftrace_mod_load`, `struct ftrace_mod_map`, `struct ftrace_mod_func`: cached module filter requests and module/init-memory symbol preservation for kallsyms lookup.

Key externally visible functions include `register_ftrace_function()`, `unregister_ftrace_function()`, `ftrace_set_filter_ip()`, `ftrace_set_filter_ips()`, `ftrace_set_filter()`, `ftrace_set_notrace()`, `ftrace_set_global_filter()`, `ftrace_set_global_notrace()`, `ftrace_free_filter()`, `ftrace_lookup_symbols()`, direct-call helpers when enabled, function-probe helpers, module hooks, tracefs initialization hooks, and PID follow/reset helpers.

## Control Flow

Registration starts at `register_ftrace_function()`, which serializes with direct-call state, prepares IPMODIFY/direct sharing, and calls `register_ftrace_function_nolock()`. That path initializes ops, takes `ftrace_lock`, and calls `ftrace_startup()`. Startup registers the ops in the RCU-protected list, enables IPMODIFY accounting, increments record refcounts through filter matching, may request text updates, and runs architecture code modification. Unregistration mirrors this with `ftrace_shutdown()`, decrements record refcounts, updates text back to NOPs or alternate call targets, waits for RCU/task quiescence for dynamic ops, and frees allocated trampolines.

Dispatch selection is handled by `update_ftrace_function()`. With no callbacks it selects `ftrace_stub`; with a single compatible callback it can select that callback or an assist function; otherwise it selects `ftrace_ops_list_func`. The list function iterates `ftrace_ops_list`, checks recursion, RCU watching, and `ftrace_ops_test()` filter membership, then invokes matching callbacks.

Dynamic call-site updates flow through `ftrace_hash_rec_enable()` and `ftrace_hash_rec_disable()`, which call `__ftrace_hash_rec_update()` to adjust per-record counts and flags. `ftrace_modify_all_code()` then routes to `ftrace_replace_code()`, which calls `__ftrace_replace_code()` per record. That function compares desired and current record state, then calls arch patching operations to make a call, make a NOP, or modify an existing call target.

Filter updates parse tracefs writes or exported API input into temporary hashes. On release or API completion, `ftrace_hash_move_and_update_ops()` swaps hashes under locks, updates IPMODIFY constraints, updates per-record flags, patches text if needed, and frees old hashes after RCU where necessary. Subops rebuild manager hashes from enabled subops so one manager ops covers the union/intersection policy needed by its children.

Module flow has three phases. `ftrace_module_init()` builds records for module call sites and converts them to NOPs while records are disabled. `ftrace_module_enable()` validates records after module text is read-only, accounts for existing enabled tracers, patches matching module sites, and processes cached `:mod:` filters. `ftrace_release_mod()` removes module pages and clears stale hash entries when a module unloads.

PID filtering is driven by `set_ftrace_pid` and `set_ftrace_notrace_pid`. Writes create or replace `trace_pid_list` instances, register a scheduler switch probe when needed, update per-CPU `ftrace_ignore_pid`, switch PID-enabled ops to `ftrace_pid_func`, and repatch startup state. Fork/exit follow hooks can propagate PID filters to children or remove exited tasks.

## Dependencies

This file depends on core kernel facilities: RCU, task RCU, raw and normal mutex locking, stop_machine, module lifecycle, kallsyms, tracefs, sysctl, seq_file, trace parser helpers, security lockdown, perf text-poke/ksymbol events, kprobes, scheduler tracepoints, and memory allocation.

It includes local tracing headers `ftrace_internal.h`, `trace_output.h`, and `trace_stat.h`. It also relies heavily on declarations from public ftrace and tracing headers for `struct ftrace_ops`, `struct dyn_ftrace`, record flag definitions, trace array state, graph tracer hooks, PID trace helpers, and architecture ftrace hooks.

Many sections are conditional on `CONFIG_DYNAMIC_FTRACE`, `CONFIG_FUNCTION_PROFILER`, `CONFIG_FUNCTION_GRAPH_TRACER`, `CONFIG_DYNAMIC_FTRACE_WITH_DIRECT_CALLS`, `CONFIG_DYNAMIC_FTRACE_WITH_CALL_OPS`, `CONFIG_DYNAMIC_FTRACE_WITH_REGS`, `CONFIG_MODULES`, `CONFIG_SYSCTL`, and startup validation options.

## Integration Points

- Tracefs files created here include `available_filter_functions`, `available_filter_functions_addrs`, `enabled_functions`, `touched_functions`, `set_ftrace_filter`, `set_ftrace_notrace`, `set_graph_function`, `set_graph_notrace`, `set_ftrace_pid`, and `set_ftrace_notrace_pid`.
- Boot parameters parsed here include `ftrace_filter=`, `ftrace_notrace=`, `ftrace_graph_filter=`, `ftrace_graph_notrace=`, and `ftrace_graph_max_depth=`.
- The sysctl `kernel/ftrace_enabled` toggles global ftrace operation unless permanent ops prevent disabling.
- Module loading/unloading invokes `ftrace_module_init()`, `ftrace_module_enable()`, `ftrace_release_mod()`, and init-memory cleanup calls `ftrace_free_init_mem()`/`ftrace_free_mem()`.
- Kallsyms integration exposes allocated ftrace trampolines and saved module/init function mappings.
- Scheduler tracepoints integrate PID filtering and fork/exit following.
- Kprobe integration appears in shutdown via `kprobe_ftrace_kill()`.
- Function profiling registers an internal `ftrace_profile_ops` and emits tracefs/stat output when profiling support is enabled.

## Risks

The highest risk is concurrency around live code patching. The file mixes `ftrace_lock`, per-ops regex locks, `direct_mutex`, RCU, task RCU, stop_machine, preemption disabling, scheduler tracepoints, and module text state. Incorrect ordering can cause stale callbacks, use-after-free, or patching while code is executing.

Filter hash semantics are subtle. `EMPTY_HASH` may mean "all functions" for filter hashes but "none excluded" for notrace hashes, and some paths temporarily use `NULL` for "all" during IPMODIFY validation. Reusing helper functions without preserving that convention can invert trace scope.

Direct calls and IPMODIFY are address-sensitive. The code rejects broad filters for IPMODIFY, checks conflicts with existing direct functions, and uses callbacks to negotiate sharing. Mistakes here can lead to two mechanisms trying to change the same instruction pointer behavior.

Module handling must avoid stale addresses after unload. Hash entries are zeroed rather than immediately removed in some paths to prevent future matches, and module maps are RCU-freed. Any change here must consider readers in `ftrace_location_range()` and kallsyms callbacks.

PID filtering changes callback dispatch (`ops->func`) dynamically and depends on scheduler updates to per-CPU ignore state. Reset paths must synchronize with RCU and update all CPUs, or tasks may be traced or skipped incorrectly.

Error paths often intentionally leave ftrace disabled via `ftrace_kill()` after detected patching anomalies. Recovery is limited once `ftrace_disabled` is set.

## Test/Build Signals

Build coverage depends on many config combinations. Important build signals are successful compilation with dynamic ftrace on and off, function graph tracer, function profiler, modules, direct calls, call-ops, regs support, sysctl, and weak-function startup validation.

Runtime signals include successful creation and reading of tracefs files, correct filter/notrace behavior through `set_ftrace_filter` and `set_ftrace_notrace`, correct PID filtering through `set_ftrace_pid` and `set_ftrace_notrace_pid`, module filters applying after module load, clean module unload without stale symbols, and `kernel.ftrace_enabled` toggling without warnings.

Self-test style signals are absence of `ftrace bug` reports, absence of `FTRACE_WARN_ON` shutdowns, correct `available_filter_functions` sorting when enabled, successful function profiling enable/disable, and direct-call/IPMODIFY operations returning expected `-EINVAL`, `-EBUSY`, `-ENOMEM`, or success values under conflict tests.
