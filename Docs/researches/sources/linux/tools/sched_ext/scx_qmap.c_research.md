# Research: sources/linux/tools/sched_ext/scx_qmap.c

## Purpose
This userspace loader configures and runs the qmap sched_ext example. It exposes many test knobs for slices, induced errors/stalls, dispatch batching, high-priority boosting, partial switching, immediate enqueue behavior, cgroup sub-scheduler attachment, dump sizing, and verbosity.

## Important APIs/Data Structures
It uses `struct scx_qmap` skeleton APIs, `SCX_OPS_OPEN/LOAD/ATTACH`, `UEI_REPORT()`, and rodata/BSS fields that map directly to qmap BPF controls. It also edits `struct_ops.qmap_ops->flags`, `exit_dump_len`, and `sub_cgroup_id`.

## Control Flow
`main()` opens the skeleton, sets the default slice from kernel enum values, parses CLI options, writes BPF rodata and struct_ops flags, loads and attaches qmap, then prints statistics every second until signal or UEI exit. Unlike other loaders, it does not restart on CPU hotplug because the BPF program implements CPU online/offline callbacks.

## Dependencies
It depends on libbpf, generated `scx_qmap.bpf.skel.h`, `scx/common.h`, `stat()` for cgroup inode IDs, and the qmap BPF object.

## Integration Points
It is the control surface for `scx_qmap.bpf.c`. Options set fields such as `stall_user_nth`, `dsp_batch`, `highpri_boosting`, `sub_cgroup_id`, `always_enq_immed`, and `immed_stress_nth`.

## Risks
Several options intentionally degrade or break scheduling for testing. `-c` uses `st_ino` as a cgroup ID contract with sched_ext sub-scheduler support. No restart on hotplug assumes the BPF callbacks are sufficient.

## Test/Build Signals
Runtime output reports enqueue/dispatch delta, reenqueue, dequeue, core execution, direct dispatch, expedited counts, and optional cpuperf min/avg/max when the ksym is available.
