# Research: sources/linux/tools/sched_ext/include/scx/common.bpf.h

## Purpose
This is the central BPF-side sched_ext support header. It declares sched_ext kfuncs, BPF struct_ops macros, verifier-friendly helpers, task/cgroup/cpumask APIs, time/math utilities, DSQ helpers, exit/dump formatting wrappers, and compatibility includes.

## Important APIs/Data Structures
Important macros include `BPF_STRUCT_OPS`, `BPF_STRUCT_OPS_SLEEPABLE`, `RESIZABLE_ARRAY`, `MEMBER_VPTR`, `ARRAY_ELEM_PTR`, `READ_ONCE`, `WRITE_ONCE`, `scx_bpf_exit`, `scx_bpf_error`, and `scx_bpf_dump`. It declares kfuncs for DSQ creation/insertion/movement, CPU picking, idle masks, task/cgroup references, BPF lists/rbtree, cpumasks, and event stats. Shadow structs `rq___local` and `irqtime___local` provide CO-RE access to scheduler clocks.

## Control Flow
The header is mostly inline support code. It uses compile-time and load-time CO-RE checks to select available fields and helpers. Runtime helpers perform safe pointer calculations, weighted scaling, clock reads, cpumask iteration, and sched_ext diagnostic formatting.

## Dependencies
It depends on generated `vmlinux.h`, BPF helper/tracing headers, kernel BTF, sched_ext kfuncs, `user_exit_info.bpf.h`, `enum_defs.autogen.h`, and then includes `compat.bpf.h` and `enums.bpf.h`.

## Integration Points
Every listed BPF scheduler includes this header. It is the interface between sample schedulers and kernel sched_ext struct_ops, DSQs, timers, cpumasks, task storage, and cgroup storage.

## Risks
Because it declares many weak or version-sensitive kfuncs, misuse without availability checks can fail at load or runtime. Verifier-oriented inline assembly in pointer helpers is subtle. Clock helpers require correct callback locking context.

## Test/Build Signals
Compilation of BPF schedulers and successful verifier load are the primary signals. The `_Static_assert` on 64-bit enum high bits catches broken `vmlinux.h` generation caused by older clang/pahole combinations.
