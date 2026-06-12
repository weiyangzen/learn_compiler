# Research: sources/linux/drivers/cpuidle/cpuidle-arm.c

## Purpose
This is the generic DT-backed ARM cpuidle driver. It creates one cpuidle driver instance per present CPU, seeds state 0 with architectural WFI, fills in deeper states from device tree, and uses the architecture’s `arm_cpuidle_suspend` backend for entry.

## Important APIs/Data Structures
- `arm_idle_driver` is the template `cpuidle_driver` with a built-in WFI state.
- `arm_idle_state_match[]` maps `arm,idle-state` DT nodes to `arm_enter_idle_state()`.
- `arm_idle_init_cpu()` clones the template driver, parses DT idle states with `dt_init_idle_driver()`, initializes architecture-specific backend data with `arm_cpuidle_init()`, and registers the driver.

## Control Flow
- `arm_idle_init()` iterates over all present CPUs and initializes a dedicated cpuidle driver for each.
- For each CPU, `dt_init_idle_driver()` populates deeper idle states starting at index 1, then `arm_cpuidle_init()` sets up backend suspend data.
- On idle entry, `arm_enter_idle_state()` delegates to `CPU_PM_CPU_IDLE_ENTER(arm_cpuidle_suspend, idx)`.
- If any CPU initialization fails, previously registered per-CPU drivers are unregistered and freed.

## Dependencies
- CPU idle framework plus cooling registration.
- ARM architecture cpuidle backend from `<asm/cpuidle.h>`.
- DT idle-state parsing support from `dt_idle_states.h`.

## Integration Points
- Enabled by `CONFIG_ARM_CPUIDLE`.
- Uses one driver per CPU rather than a single shared driver, which matches DT parsing and backend initialization expectations.
- Registers with the CPU cooling infrastructure after successful cpuidle registration.

## Risks
- If DT only describes WFI or deeper state parsing fails, initialization aborts because the generic arch idle path already covers plain WFI.
- Error handling has to roll back multiple independently allocated per-CPU drivers.
- Behavior depends on architecture hooks returning sensible results for each CPU.

## Test/Build Signals
- Entered by `device_initcall(arm_idle_init)`.
- Positive signals are successful DT idle-state parsing beyond state 0 and successful `arm_cpuidle_init()` on each CPU.
- Common failure signals are missing DT idle states or platform backend initialization returning `-ENXIO`/`-EOPNOTSUPP`.
