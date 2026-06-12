# Research: sources/linux/arch/riscv/kernel/cpu-hotplug.c

## Purpose
Provides the RISC-V architecture hooks required by the generic CPU hotplug core to stop, disable, and finalize CPUs.

## Important APIs/Data Structures
- `cpu_has_hotplug()`.
- `__cpu_disable()`.
- `arch_cpuhp_cleanup_dead_cpu()`.
- `arch_cpu_idle_dead()`.
- Uses the active `cpu_ops` implementation to stop CPUs and optionally verify stopped state.

## Control Flow
The generic hotplug framework first checks `cpu_has_hotplug()`. On the target CPU, `__cpu_disable()` removes topology/NUMA visibility, marks the CPU offline, disables IPIs, and migrates IRQs away. On the control CPU, `arch_cpuhp_cleanup_dead_cpu()` clears stale mm cpumasks and optionally asks firmware whether the hart really stopped. The dying CPU’s idle thread runs `arch_cpu_idle_dead()`, reports death to cpuhp, and invokes `cpu_ops->cpu_stop()` as the terminal handoff.

## Dependencies
Uses generic CPU hotplug, scheduler hotplug, IRQ migration, NUMA/topology removal, and architecture CPU operations.

## Integration Points
Bridges the generic hotplug state machine to the RISC-V backend implementations in `cpu_ops_sbi.c` or other `cpu_ops` providers selected by `cpu_ops.c`.

## Risks
- If `cpu_ops->cpu_stop` is absent, hotplug is unsupported.
- Incorrect firmware stop reporting can leave stale harts running after Linux believes they are offline.

## Test/Build Signals
- `CONFIG_HOTPLUG_CPU` in backend files is the practical build signal.
- Runtime logs `CPU%u: off` and warning paths expose stop verification outcomes.
