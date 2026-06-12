# Research: sources/linux/kernel/sched/ext_idle.h

## Purpose

`ext_idle.h` is the local interface for sched-ext idle tracking and CPU selection. It declares the built-in idle selection lifecycle, the default CPU selection function, and the BTF kfunc ID sets exported by `ext_idle.c`.

## Important APIs/Data Structures

- Forward declaration: `struct sched_ext_ops`, used to configure idle behavior without including the full sched-ext operation table here.
- BTF kfunc sets: `scx_kfunc_ids_idle` for idle helper kfuncs and `scx_kfunc_ids_select_cpu` for select-CPU helper kfuncs.
- Topology and mask lifecycle: `scx_idle_update_selcpu_topology(struct sched_ext_ops *ops)`, `scx_idle_init_masks()`, `scx_idle_enable(struct sched_ext_ops *ops)`, `scx_idle_disable()`, and `scx_idle_init()`.
- CPU selection API: `scx_select_cpu_dfl(struct task_struct *p, s32 prev_cpu, u64 wake_flags, const struct cpumask *cpus_allowed, u64 flags)`.

The declarations expose `struct task_struct`, `struct cpumask`, signed CPU ids (`s32`), and flag fields (`u64`) as the primary data exchanged with caller code.

## Control Flow

This header does not implement logic directly. It defines the call graph boundary for idle support. Initialization code is expected to allocate masks with `scx_idle_init_masks()` and register kfuncs with `scx_idle_init()`. When a sched-ext scheduler is loaded or reconfigured, callers can update topology selection with `scx_idle_update_selcpu_topology()` and turn idle tracking on with `scx_idle_enable()`. When the scheduler is disabled, `scx_idle_disable()` shuts off the static-key-controlled idle facilities.

CPU selection flows through `scx_select_cpu_dfl()`. Callers provide the task, previous CPU, wake flags, an optional allowed cpumask, and idle-pick flags. The implementation then returns a selected idle CPU or a negative error-style value when no suitable idle CPU is available.

## Dependencies

The interface depends on scheduler core types and sched-ext operation flags defined outside this header. It also depends on BTF kfunc infrastructure through the exported `btf_id_set8` symbols. The include guard `_KERNEL_SCHED_EXT_IDLE_H` prevents duplicate declarations when included by multiple scheduler-internal files.

## Integration Points

`ext_idle.c` implements every declaration in this header. Other sched-ext internals can use this header to initialize idle masks, update topology-aware default selection, expose BPF helper kfuncs, and invoke the default CPU picker. `ext.h` separately exposes idle update entry points to the broader scheduler core; this header is more focused on the idle selection subsystem itself.

## Risks

Because only declarations appear here, most risks are API contract risks. `scx_select_cpu_dfl()` accepts an optional `cpus_allowed` mask plus task affinity, so callers must pass masks that remain valid for the duration expected by the implementation. The lifecycle functions imply ordering: using selection before mask initialization or kfunc registration before the underlying implementation is ready would be invalid. The BTF ID symbols must stay synchronized with the kfunc definitions and registration logic in the implementation.

## Test/Build Signals

Build signals include successful inclusion from `ext_idle.c` and other sched-ext scheduler internals without duplicate definitions, plus BTF ID set symbol resolution. Runtime coverage should verify that idle masks are initialized before enablement, topology updates can be applied for a scheduler's `sched_ext_ops`, the default CPU selector returns expected CPUs or negative values, and kfunc registration through `scx_idle_init()` makes the declared BTF sets available to the intended BPF program types.
