# Research: sources/linux/include/linux/sched/numa_balancing.h

## Purpose
Defines the scheduler/MM interface for automatic NUMA balancing based on memory access faults and task placement.

## Important APIs/Data Structures
Defines task NUMA fault flags `TNF_*`, `enum numa_vmaskip_reason`, and APIs `task_numa_fault()`, `task_numa_group_id()`, `set_numabalancing_state()`, `task_numa_free()`, and `should_numa_migrate_memory()` with stubs when disabled.

## Control Flow
MM fault paths report page access locality through `task_numa_fault()`. Scheduler NUMA code groups tasks, decides whether memory should migrate toward a destination CPU, and frees per-task NUMA state on task teardown. Disabled configs accept migration by default in `should_numa_migrate_memory()` and otherwise no-op.

## Dependencies
Includes `linux/sched.h`; depends on `CONFIG_NUMA_BALANCING`, `task_struct`, `folio`, node IDs, and CPU destination information.

## Integration Points
Bridges page-fault handling, task placement, memory migration, and NUMA group tracking.

## Risks
Incorrect fault flags can bias task or memory placement. Disabled config behavior returning true for migration checks must be interpreted carefully by callers.

## Test/Build Signals
Build with NUMA balancing on/off. Runtime signals include NUMA balancing selftests, page migration traces, task group ID behavior, and workload locality measurements.
