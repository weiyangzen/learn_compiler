# Research: sources/linux/kernel/taskstats.c

## Purpose
`taskstats.c` exports per-task, per-thread-group, and cgroup accounting statistics to userspace through generic netlink. It also sends task exit statistics to registered per-CPU listeners.

## Important APIs/data structures
- `TASKSTATS_CPUMASK_MAXLEN` bounds user-provided CPU-list strings.
- `taskstats_seqnum` is a per-CPU sequence counter for unsolicited exit messages.
- `taskstats_cache` allocates `struct taskstats` storage for thread-group accumulation.
- `struct listener` and per-CPU `struct listener_list` track netlink port IDs registered for exit data.
- `prepare_reply()`, `send_reply()`, and `send_cpu_listeners()` build and deliver generic netlink messages.
- `fill_stats()`, `fill_stats_for_pid()`, `fill_stats_for_tgid()`, and `fill_tgid_exit()` collect accounting data.
- `taskstats_exit()` is the exit hook that emits registered listener messages.

## Control flow
Generic netlink commands dispatch through `taskstats_user_cmd()` or `cgroupstats_user_cmd()`. PID and TGID queries allocate a reply, reserve nested attributes, fill stats, and send a unicast reply. Register and deregister commands parse a CPU mask and mutate listener lists under per-CPU semaphores. On task exit, the hook optionally allocates thread-group stats, accumulates exit data, builds a PID and optionally TGID message, and multicasts by unicast cloning to all listeners on the current CPU list.

## Dependencies
This file depends on generic netlink, pid namespaces, user namespaces, cgroups, delay accounting, BSD accounting, extended accounting, task CPU time, cpumasks, slab caches, and per-CPU listener state.

## Integration points
Userspace taskstats tools communicate through the `TASKSTATS_GENL_NAME` family. Process exit code calls `taskstats_exit()`. Early initialization must call `taskstats_init_early()` to create the cache and listener lists before the late netlink family registration.

## Risks
Namespace restrictions intentionally allow CPU listener registration only from init user and pid namespaces. Listener cleanup depends on detecting `-ECONNREFUSED`. Allocation failures can drop notifications. The local source contains suspicious duplicated or extra lines, including an extra closing brace in `fill_stats_for_tgid()` and duplicate `goto err;` in `cmd_attr_tgid()`, which are build or control-flow risks in this tree.

## Test/build signals
`late_initcall(taskstats_init)` registers the generic netlink family and logs the taskstats version. Build coverage depends on taskstats, cgroupstats, delay accounting, and generic netlink configs. Runtime tests should cover PID/TGID query replies, cgroup FD queries, listener register/deregister, and exit notification delivery.
