# Research: sources/linux/kernel/trace/fprobe.c

## Purpose

`fprobe.c` implements fprobe, a function-probe abstraction built on ftrace and function graph tracing. It lets users register entry-only or entry-plus-exit handlers by symbol patterns, symbol arrays, or ftrace IP arrays, multiplexes probes by function address through hash tables, and handles module unload cleanup.

## Important APIs/Data Structures

- Public registration APIs are `register_fprobe()`, `register_fprobe_ips()`, `register_fprobe_syms()`, `unregister_fprobe_async()`, `unregister_fprobe()`, `fprobe_count_ips_from_filter()`, and `fprobe_is_registered()`.
- `fprobe_table[]` tracks registered `struct fprobe` instances by fprobe pointer.
- `fprobe_ip_table` is an `rhltable` keyed by ftrace IP address, with `struct fprobe_hlist_node` entries for address-to-probe lookup.
- `fprobe_mutex` serializes table mutation, ftrace filter updates, and registration state transitions.
- `fprobe_graph_ops` is the shared `struct fgraph_ops` used for probes with exit handlers.
- Under ftrace-with-args/regs builds, `fprobe_ftrace_ops` handles entry-only fprobes directly through ftrace without graph tracing.
- Generic or architecture-specific fprobe headers store `struct fprobe *` plus per-entry data size on the fgraph shadow stack.

## Control Flow

- Registration by pattern uses `get_ips_from_filter()` to count and collect ftrace locations matching glob filters and optional notfilters, including module symbols when enabled. Registration by symbol array uses sorted `ftrace_lookup_symbols()`.
- `register_fprobe_ips()` rejects duplicate registration, initializes the fprobe hlist array, installs IPs into either direct ftrace entry handling or shared fgraph handling, adds the fprobe to `fprobe_table`, and inserts each address node into `fprobe_ip_table`.
- Entry-only probes call `fprobe_ftrace_entry()`: ftrace recursion protection disables preemption, RCU lookup finds all nodes for the current IP, disabled or exit-handler probes are skipped, and entry handlers run directly or through kprobe-compatible busy guards.
- Probes with exit handlers call `fprobe_fgraph_entry()`: it first totals required shadow-stack words for all exit probes on the function, reserves data with `fgraph_reserve_data()`, invokes entry handlers, and writes per-probe headers/data only for probes whose entry handler allowed the exit callback.
- Function return calls `fprobe_return()`: it retrieves the stored fgraph data, walks encoded fprobe headers, checks that each fprobe is still registered and enabled, and invokes `exit_handler`.
- Unregister removes address nodes, removes no-longer-needed IPs from ftrace filters, unregisters shared ftrace/fgraph ops when counts drop to zero, frees the hlist array through RCU, and optionally waits for an RCU grace period.
- Module unload notifier walks `fprobe_ip_table`, removes nodes whose addresses live in the going module, and updates ftrace filters in batches.

## Dependencies

- ftrace for function IP lookup, filters, direct entry callbacks, and symbol resolution.
- fgraph for exit-handler support and per-entry shadow-stack storage.
- kprobe state helpers when fprobe handlers are shared with kprobes.
- rhashtable/rhltable and RCU hlist traversal for lockless callback-time lookup.
- kallsyms and module kallsyms for filter-based registration and module text reference management.
- Module notifier infrastructure for unloading cleanup.

## Integration Points

- BPF kprobe multi links in `bpf_trace.c` register embedded `struct fprobe` objects through `register_fprobe_ips()`.
- External kernel users can register `struct fprobe` callbacks by glob filter, symbol list, or ftrace-location IPs.
- fprobe entry data uses `fgraph_reserve_data()`/`fgraph_retrieve_data()` from `fgraph.c`, so fprobe exit callbacks depend on function graph tracing being registered.
- When `fprobe_shared_with_kprobes(fp)` is true, fprobe entry callbacks respect kprobe recursion semantics with `kprobe_running()`, `kprobe_busy_begin()`, and `kprobe_busy_end()`.

## Risks

- Registration and callback lookup use different synchronization modes; callback paths rely on RCU visibility and must tolerate nodes whose `fp` pointer has been cleared.
- Memory allocation failure during unregister can leave individual ftrace filters stale until the last fprobe unregisters, though nodes are still removed to avoid wrong callbacks.
- Entry-data sizing is bounded by `MAX_FPROBE_DATA_SIZE`; incorrect size alignment or header accounting would corrupt fgraph data.
- Module unload cleanup must remove IPs from both fgraph and ftrace paths, or callbacks could target unloaded module text.
- Entry handlers returning nonzero intentionally skip exit handlers without incrementing `nmissed`; consumers must understand this contract.
- Builds without dynamic ftrace args/regs route all probes through fgraph and return `-ENOENT` for direct ftrace entry-only setup.

## Test/Build Signals

- Build should cover configurations with and without `CONFIG_DYNAMIC_FTRACE_WITH_ARGS`/`CONFIG_DYNAMIC_FTRACE_WITH_REGS`, `CONFIG_MODULES`, architecture fprobe header encoding, and graph tracing support.
- API tests should register by filter, symbol list, and IP list; reject invalid inputs; reject duplicate registrations; and unregister both async and sync.
- Runtime tests should verify entry-only callbacks, entry-plus-exit callbacks with per-entry data, disabled probes, kprobe-shared recursion behavior, and `nmissed` accounting on reservation failure.
- Module tests should register fprobes on module symbols, unload the module, and confirm hash nodes and ftrace filters are cleaned without stale callbacks.
