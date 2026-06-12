# Research: sources/linux/kernel/sched/ext_idle.c

## Purpose

`ext_idle.c` implements built-in idle CPU tracking and default idle CPU selection for sched-ext. It maintains global or per-NUMA-node idle CPU masks, tracks fully idle SMT cores, chooses idle CPUs with cache and NUMA locality preferences, exposes idle-selection helpers as BPF kfuncs, and registers the relevant BTF kfunc ID sets.

## Important APIs/Data Structures

- Static keys: `scx_builtin_idle_enabled`, `scx_builtin_idle_per_node`, `scx_selcpu_topo_llc`, and `scx_selcpu_topo_numa` enable or disable idle tracking and topology-aware selection paths.
- `struct scx_idle_cpus` holds two cpumasks: `cpu` for idle CPUs and `smt` for fully idle SMT core candidates.
- Mask storage: `scx_idle_global_masks`, `scx_idle_node_masks`, and per-CPU scratch masks `local_idle_cpumask`, `local_llc_idle_cpumask`, and `local_numa_idle_cpumask`.
- Internal selection helpers include `scx_idle_test_and_clear_cpu()`, `pick_idle_cpu_in_node()`, `pick_idle_cpu_from_online_nodes()`, `scx_pick_idle_cpu()`, `llc_span()`, `numa_span()`, and `scx_select_cpu_dfl()`.
- Lifecycle functions: `scx_idle_init_masks()`, `scx_idle_update_selcpu_topology()`, `scx_idle_enable()`, `scx_idle_disable()`, `__scx_update_idle()`, and `scx_idle_init()`.
- BPF kfuncs include CPU/node lookup, default CPU selection, cpumask accessors, test-and-clear idle, pick-idle, and pick-any helpers.

## Control Flow

Initialization starts with `scx_idle_init_masks()`, which allocates global masks, per-node masks for `nr_node_ids`, and per-CPU scratch masks. `scx_idle_init()` later registers BTF kfunc ID sets for idle helpers and select-CPU helpers across allowed BPF program types.

When a sched-ext scheduler is enabled, `scx_idle_enable()` decides whether built-in idle tracking remains active. Built-in tracking is enabled when `ops.update_idle` is absent or `SCX_OPS_KEEP_BUILTIN_IDLE` is set. Per-node tracking follows `SCX_OPS_BUILTIN_IDLE_PER_NODE`. `reset_idle_masks()` seeds masks optimistically from online CPUs, globally or per node. `scx_idle_disable()` turns the built-in and per-node static keys off.

Idle transitions enter through `__scx_update_idle()`, with the rq lock asserted. If built-in tracking is active, true transitions or idle-thread refreshes update the relevant cpumasks through `update_builtin_idle()`. For SMT, a core enters the SMT idle mask only when all siblings are idle; leaving idle clears the sibling set. If `ops.update_idle` exists, `do_notify` is true, and the scheduler is not bypassing that CPU, the BPF callback is invoked after built-in mask updates.

Default CPU selection in `scx_select_cpu_dfl()` intersects optional allowed masks with task affinity, builds local LLC and NUMA subsets under RCU, handles `SCX_WAKE_SYNC`, then prefers fully idle SMT cores, previous CPU reuse, previous SMT sibling, same LLC, same NUMA node, and finally any allowed idle CPU. If per-node tracking is enabled, searches start from the previous CPU's NUMA node and may expand by increasing node distance unless `SCX_PICK_IDLE_IN_NODE` is set.

BPF kfuncs wrap this machinery with scheduler lookup, context filtering, idle-tracking availability checks, CPU/node validation, and lock handling for task affinity access. Selection kfuncs may take `p->pi_lock` themselves in unlocked contexts, but reject unsafe cross-task use when an unrelated rq is already locked.

## Dependencies

The implementation depends on cpumask APIs, NUMA node masks and distance iteration, scheduler domain pointers `sd_llc` and `sd_numa`, SMT helpers, static branches, RCU, runqueue locking, BTF kfunc registration, BPF program aux-to-scheduler resolution, and sched-ext internal helpers such as `SCX_HAS_OP`, `SCX_CALL_OP`, `scx_bypassing()`, `ops_cpu_valid()`, and `scx_kfunc_context_filter()`.

## Integration Points

`ext_idle.c` backs the public declarations in `ext_idle.h` and the `scx_update_idle()` wrapper in `ext.h`. It supplies the default implementation used by BPF schedulers through `scx_bpf_select_cpu_dfl()` and related helpers. It also integrates with `sched_ext_ops.flags`, especially `SCX_OPS_KEEP_BUILTIN_IDLE` and `SCX_OPS_BUILTIN_IDLE_PER_NODE`, and with `sched_ext_ops.update_idle` ordering so BPF schedulers can coordinate enqueue and idle notifications.

## Risks

Idle masks are optimization-oriented and can race with actual CPU state; `test_and_clear` claims CPUs but may return busy as state changes. SMT mask handling is deliberately racy and self-correcting, so logic must not depend on it as an exact invariant. Per-node mode changes helper semantics: global idle cpumask helpers reject per-node tracking and per-node helpers reject invalid or disabled node tracking. `pick_idle_cpu_from_online_nodes()` is O(N^2) over NUMA nodes in the documented case. The kfunc selection path has subtle locking requirements around `p->cpus_ptr`, `p->nr_cpus_allowed`, `pi_lock`, and rq locks.

## Test/Build Signals

Build coverage should include NUMA and non-NUMA kernels, SMT and non-SMT kernels, `CONFIG_SCHED_MC`, and BPF kfunc registration for struct_ops, tracing, and syscall program types. Runtime tests should exercise schedulers with and without `ops.update_idle`, with `SCX_OPS_KEEP_BUILTIN_IDLE`, with per-node tracking, and with topology updates that enable or disable LLC and NUMA static branches. Behavioral signals include correct idle mask updates across idle enter/exit, default CPU selection under affinity restrictions, `SCX_WAKE_SYNC` placement, migration-disabled or single-CPU tasks through kfunc selection, invalid node/CPU error paths, and fallback behavior from pick-idle to pick-any helpers.
