# Research: sources/linux/include/linux/sched/ext.h

## Purpose
Defines task-side data structures and constants for the BPF extensible scheduler class, plus no-op stubs when the feature is disabled.

## Important APIs/Data Structures
When `CONFIG_SCHED_CLASS_EXT` is enabled, it defines `enum scx_public_consts`, dispatch queue ID flags, `struct scx_dispatch_q`, scheduler-extension task flags, `struct scx_dsq_list_node`, `INIT_DSQ_LIST_CURSOR`, `struct sched_ext_entity`, and functions `sched_ext_dead()`, `print_scx_info()`, `scx_softlockup()`, `scx_hardlockup()`, and `scx_rcu_cpu_stall()`. It also defines `struct scx_task_group` shape for cgroup integration.

## Control Flow
Tasks embed `sched_ext_entity` in `task_struct`. BPF schedulers dispatch tasks through DSQs identified by built-in or user IDs. Entity flags track initialization, queueing, custody, reenqueues, dispatch queue ordering, sticky/selected CPUs, and runtime slice state. Disabled configs replace external hooks with inert inline stubs.

## Dependencies
Depends on `CONFIG_SCHED_CLASS_EXT`, linked lists, rhashtable types, RCU, rbtrees, raw spinlocks, cgroups, and BPF scheduler implementation files.

## Integration Points
Integrated directly into `task_struct` through `linux/sched.h`; scheduler core, cgroup scheduling, BPF kfuncs, and lockup reporting use these structures to delegate scheduling policy to BPF programs.

## Risks
Flag bit fields encode multiple state machines; incorrect transitions can lose tasks or double-enqueue them. DSQ IDs reserve high bits for built-ins, so user-created IDs must not collide. Disabled builds must not depend on side effects from stubbed hooks.

## Test/Build Signals
Build with sched-ext on/off and cgroups/core scheduling combinations. Runtime signals include BPF scheduler selftests, DSQ insertion/removal tests, lockup reporting, and task lifecycle cleanup through `sched_ext_dead()`.
