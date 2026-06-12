# Research: sources/linux/arch/arm/kernel/cpuidle.c

## Purpose
Maps device-tree `enable-method` strings to ARM `cpuidle_ops` implementations and initializes per-CPU idle backends.

## Important APIs/Data Structures
Defines `arm_cpuidle_simple_enter()`, `arm_cpuidle_suspend()`, `arm_cpuidle_init()`, and internal lookup helpers. Uses linker section `__cpuidle_method_of_table`, per-CPU `cpuidle_ops[NR_CPUS]`, `struct cpuidle_ops`, and `struct device_node`.

## Control Flow
`arm_cpuidle_init(cpu)` gets the CPU DT node, reads `enable-method`, finds a matching registered backend with `arm_cpuidle_get_ops()`, copies the selected ops out of `__initconst` storage, and invokes the backend’s `init()` callback. During runtime, `arm_cpuidle_suspend()` dispatches to the stored per-CPU suspend callback.

## Dependencies
Depends on DT CPU nodes, `of_cpu_device_node_get()`, ARM cpuidle backend registrations in the linker table, and low-level `cpu_do_idle()` for the simple wrapper.

## Integration Points
Bridges generic cpuidle framework policy with SoC-specific ARM idle implementations selected by firmware description rather than hardcoded platform tables.

## Risks
Unsupported or incomplete `enable-method` backends fail initialization. Because the table is copied out of init-only storage, any missed copy would leave dangling references after init memory is freed.

## Test/Build Signals
Runtime notices identify the chosen `enable-method`. Initialization return codes distinguish missing DT nodes, unsupported methods, and backend setup failures.
