# Research: sources/linux/kernel/trace/rv/monitors/deadline/deadline.h

## Purpose
Provides shared helper code for deadline RV monitors. It normalizes deadline task and server identity, extracts scheduler policy changes from syscall arguments, and preallocates deterministic/hybrid automaton storage for deadline entities.

## Important APIs/Data Structures
- `rv_deadline` and `rv_ext_sched_class` are external integration points for the deadline container and optional sched-ext server classification.
- `should_skip_syscall_handle()`, `extract_params()`, `is_supported_type()`, `is_server_type()`, `get_server_type()`, and `get_entity_id()` hide syscall and deadline-entity details from individual monitors.
- `fair_server_id(cpu)`, `ext_server_id(cpu)`, `NO_SERVER_ID`, `EXPAND_ID()`, and `EXPAND_ID_TASK()` define the id/target pairs passed to DA/HA monitor helpers.
- `get_server()`, `init_storage()`, `handle_newtask()`, and `handle_exit()` are available only when a monitor defines `RV_MON_TYPE`, because they depend on DA/HA storage helpers.

## Control Flow
- Syscall handling first checks whether scheduler syscalls exist on the architecture, then decodes `sched_setscheduler` or `sched_setattr` arguments and strips `SCHED_RESET_ON_FORK`.
- Deadline monitors use pid ids for tasks and negative per-CPU ids for fair/ext deadline servers, so server and task states can share monitor storage without collision.
- Initialization preallocates server storage for every possible CPU and scans existing `SCHED_DEADLINE` tasks unless the caller asks to skip tasks.
- Task lifecycle handlers create storage for new deadline tasks and destroy storage when deadline tasks exit.

## Dependencies
- Includes scheduler deadline headers, syscall argument helpers, UAPI scheduler types, `copy_struct_from_user()`, task iteration, and scheduler tracepoint types.
- Depends on DA/HA monitor APIs only inside the `RV_MON_TYPE` block, keeping the basic identity helpers reusable by multiple monitor implementations.

## Integration Points
- Used by deadline-family monitors such as `nomiss` to map scheduler tracepoint `sched_dl_entity` payloads to monitor ids.
- Bridges tracepoint events, user-space scheduler syscalls, and runtime-verification storage setup for deadline tasks and servers.

## Risks
- Negative server-id formulas depend on `num_possible_cpus()` and must remain collision-free with task pids.
- Copying only the policy-bearing part of `struct sched_attr` is intentional; changing the copy size or KEEP_POLICY behavior can change monitor enrollment.
- Allocating storage from scheduler tracepoint paths can deadlock, so preallocation and lifecycle handlers are important for correctness.

## Test/Build Signals
- Build signal is successful compilation of deadline monitors including this header across architectures with or without scheduler syscalls.
- Runtime signal is correct creation/removal of monitor storage when tasks enter or leave `SCHED_DEADLINE` and when deadline servers emit tracepoint events.
