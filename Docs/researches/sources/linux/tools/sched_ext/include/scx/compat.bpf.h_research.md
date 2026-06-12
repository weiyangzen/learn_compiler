# Research: sources/linux/tools/sched_ext/include/scx/compat.bpf.h

## Purpose
This BPF-side compatibility header hides sched_ext kernel API evolution behind source-stable wrappers. It lets sample schedulers build against newer headers while loading on a range of sched_ext kernel versions.

## Important APIs/Data Structures
It defines `__COMPAT_ENUM_OR_ZERO`, wrappers for `scx_bpf_task_cgroup`, DSQ move/insert APIs, CPU selection APIs, generic reenqueue, node-aware idle CPU helpers, event counters, `scx_bpf_now`, and `SCX_OPS_DEFINE`. Many declarations use weak kfunc symbols and `bpf_ksym_exists()`.

## Control Flow
Most helpers choose at runtime or CO-RE load time between newer packed-argument kfuncs, older compat kfuncs, or fallback behavior. For example, DSQ insertion picks the bool-returning v2 function, then older void insert, then old dispatch naming. `SCX_OPS_DEFINE()` emits a `.struct_ops.link` `sched_ext_ops` object.

## Dependencies
It depends on kernel BTF, weak kfunc resolution, CO-RE enum/type existence checks, and definitions from `common.bpf.h` and generated enum availability macros.

## Integration Points
Every BPF scheduler reaches this file through `common.bpf.h`. It is critical for source compatibility across sched_ext releases and for userspace `compat.h` load/attach helpers.

## Risks
Fallbacks can mask unavailable kernel features by returning conservative behavior, but schedulers may still rely on semantics that old kernels lack. Comments identify planned removal windows, so stale compatibility code requires maintenance.

## Test/Build Signals
Successful load on multiple kernel versions is the main signal. Missing kfunc paths generally become verifier/load failures only if the wrapper cannot provide a compatible alternative.
