# Research: sources/linux/tools/testing/selftests/bpf/progs/profiler.inc.h

## Purpose

`profiler.inc.h` is the main profiler BPF implementation include. It declares maps, configuration globals, CO-RE data readers, cgroup/path helpers, and tracepoint/kprobe programs that emit process, kill, exec, fork, sysctl, and file-modification events.

## Important APIs and Data Structures

- Attachment sections: `.maps`, `kprobe/proc_sys_write`, `tracepoint/syscalls/sys_enter_kill`, `raw_tracepoint/sched_process_exit`, `raw_tracepoint/sched_process_exec`, `kretprobe/do_file_open`, `kprobe/vfs_link`, `kprobe/vfs_symlink`, `raw_tracepoint/sched_process_fork`.
- Maps/data stores: `BPF_MAP_TYPE_PERCPU_ARRAY`, `BPF_MAP_TYPE_PERF_EVENT_ARRAY`, `BPF_MAP_TYPE_HASH`.
- Callable/program entry points: `IS_ERR`, `get_userspace_pid`, `is_init_process`, `get_var_spid_index`, `populate_ancestors`, `get_var_kill_data`, `trace_var_sys_kill`, `bpf_stats_enter`, `bpf_stats_exit`, `bpf_stats_pre_submit_var_perf_event`, `read_absolute_file_path_from_dentry`, `is_ancestor_in_allowed_inodes`, plus 7 more.
- Local types: `var_kill_data_arr_t`, `any_profiler_data_t`, `kernfs_iattrs___52`, `kernfs_node___52`, `cgroup_subsys_id___local`.

## Control Flow

The include allocates per-CPU scratch space, records timing/stat counters around handlers, filters by configured devices/inodes/cgroups, populates metadata and path payloads through bounded CO-RE reads, then submits events through a perf-event array. Tracepoint and kprobe handlers share helpers so each event path first reserves the correct union member from `data_heap`, fills metadata, appends variable payload strings, and emits only when policy checks pass.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_core_read.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `profiler.h`, `err.h`, `bpf_experimental.h`, `bpf_compiler.h`, `bpf_misc.h`.
- BPF helpers/kfunc-style calls: `bpf_get_current_pid_tgid`, `bpf_probe_read_kernel`, `bpf_probe_read_kernel_str`, `bpf_cmp_likely`, `bpf_core_field_exists`, `bpf_core_enum_value`, `bpf_get_current_uid_gid`, `bpf_core_read_str`, `bpf_map_lookup_elem`, `bpf_get_current_task`, `bpf_ktime_get_ns`, `bpf_map_update_elem`, `bpf_stats_enter`, `bpf_stats_exit`, plus 6 more.
- The program depends on libbpf map-definition syntax, BTF typing, and kernel support for the listed map kinds.
- It also depends on experimental BPF kfunc support for typed kernel objects, collection nodes, or lock primitives.

## Integration Points

`profiler.inc.h` integrates with profiler selftests that configure maps, attach syscall/scheduler/VFS probes, and validate emitted event payloads and BPF function statistics.

## Risks

- CO-RE offsets and probe reads are sensitive to kernel or userspace structure layout changes and must stay bounded.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
- Map signal: userspace-visible maps should contain the expected counters, records, or scratch state after the test scenario, with no stale entries that break repeat runs.
