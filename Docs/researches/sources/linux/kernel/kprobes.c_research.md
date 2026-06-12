# Research: sources/linux/kernel/kprobes.c

## Purpose
`kprobes.c` implements generic kernel dynamic instrumentation. It manages kprobe registration, aggregation of multiple probes at one address, breakpoint/ftrace arming, optional jump optimization, return probes, blacklists, module/init-memory cleanup, and debugfs/sysctl observability.

## Important APIs and Data Structures
- Public registration APIs: `register_kprobe()`, `unregister_kprobe()`, `register_kprobes()`, `unregister_kprobes()`, `enable_kprobe()`, and `disable_kprobe()`.
- Return-probe APIs: `register_kretprobe()`, `unregister_kretprobe()`, batch variants, `kretprobe_find_ret_addr()`, and trampoline handlers.
- Global tables/lists: `kprobe_table[KPROBE_TABLE_SIZE]`, `kprobe_blacklist`, `optimizing_list`, `unoptimizing_list`, and `freeing_list`.
- Core synchronization: `kprobe_mutex`, RCU hlist traversal, `text_mutex`, CPU hotplug read locking, jump-label locking, and per-CPU `kprobe_instance`.
- Optional executable slot caches: `struct kprobe_insn_cache`, `kprobe_insn_slots`, and `kprobe_optinsn_slots`.

## Control Flow
`register_kprobe()` canonicalizes a symbol/address, rejects reregistration, validates text safety and blacklists, prepares architecture state, inserts into the hash table, arms the probe, and attempts optimization. If a probe already exists at the address, `register_aggr_kprobe()` creates or reuses an aggregator probe and links individual probes on `ap->list`.

Arming selects ftrace-backed probes when available or architecture breakpoint patching under `text_mutex`. Optimized probes are staged on lists and processed by the `kprobe-optimizer` kthread after synchronization periods.

Kretprobes install a normal entry kprobe whose pre-handler allocates or obtains a return-probe instance, patches return handling via arch hooks or rethook, and later runs the return handler from the trampoline/rethook callback.

Init paths populate blacklists, initialize architecture support, register die and module notifiers, and create debugfs files under `kprobes/`.

## Dependencies
The file depends heavily on architecture kprobe hooks, kallsyms, ftrace, modules, RCU, debugfs, sysctl, perf ksymbol events, executable memory allocation, rethook/objpool for kretprobes, static calls, jump labels, and CPU hotplug synchronization.

## Integration Points
- Kernel modules and tracing facilities use the exported probe APIs.
- Debugfs exposes `kprobes/list`, `kprobes/enabled`, and `kprobes/blacklist`.
- Sysctl `debug/kprobes-optimization` toggles jump optimization when configured.
- Module notifiers kill probes targeting module text being freed and update module-specific blacklists.
- Kallsyms integration exposes instruction slot symbols through `kprobe_get_kallsym()`.

## Risks
- The listed source includes duplicated declarations or statements, such as duplicated `kprobes_allow_optimization`, duplicated `return kzalloc_obj(struct kprobe);`, and a duplicated comment opener near the module callback. These should be verified by build.
- Text patching requires strict lock ordering across `kprobe_mutex`, `text_mutex`, CPU hotplug locks, jump-label locks, and RCU grace periods.
- Aggregated probes and optimized probes have complex lifetime transitions; wrong list movement can leave patched code or freed instruction slots reachable.
- Kretprobe instance exhaustion increments `nmissed`; under-provisioned `maxactive` loses return events.
- Address validation must block probing reserved code such as noinstr, kprobe text, CFI preambles, static call/jump-label regions, and module init text after unload.

## Test/Build Signals
- Build matrix should cover `CONFIG_KPROBES`, `CONFIG_KRETPROBES`, `CONFIG_OPTPROBES`, `CONFIG_KPROBES_ON_FTRACE`, `CONFIG_DEBUG_FS`, `CONFIG_SYSCTL`, and `CONFIG_MODULES`.
- Runtime tests should register/unregister single and aggregated probes, enable/disable globally, probe module text during load/unload, exercise kretprobes with nested returns, and toggle optimization.
- Debugfs list/blacklist output and missed-count behavior are useful observability signals.
