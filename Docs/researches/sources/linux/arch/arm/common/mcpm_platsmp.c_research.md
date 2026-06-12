# Research: sources/linux/arch/arm/common/mcpm_platsmp.c

## Purpose
Connects the generic ARM `smp_operations` hooks to MCPM so secondary CPU boot and CPU hotplug use the cluster power-management path.

## Important APIs/data structures
- `cpu_to_pcpu()`: translates logical Linux CPU IDs to physical CPU/cluster affinities using `cpu_logical_map()`.
- `mcpm_boot_secondary()`, `mcpm_secondary_init()`: SMP bring-up hooks.
- `mcpm_cpu_kill()`, `mcpm_cpu_can_disable()`, `mcpm_cpu_die()`: hotplug hooks under `CONFIG_HOTPLUG_CPU`.
- `mcpm_smp_set_ops()`: publishes the static `mcpm_smp_ops`.

## Control flow
Secondary boot clears the target entry vector, requests `mcpm_cpu_power_up()`, installs `secondary_startup` as the real entry point, then sends a wakeup IPI and `dsb_sev()`. On the inbound side, `mcpm_secondary_init()` acknowledges the CPU as powered up through `mcpm_cpu_powered_up()`. Hotplug kill waits until `mcpm_wait_for_cpu_powerdown()` succeeds, while `mcpm_cpu_die()` clears the entry vector and drops into `mcpm_cpu_power_down()`.

## Dependencies
Uses ARM SMP infrastructure from `asm/smp.h` / `asm/smp_plat.h`, MCPM APIs from `asm/mcpm.h`, and Linux SMP core types from `linux/smp.h`.

## Integration points
This is the glue between architecture SMP core code and the MCPM runtime in `mcpm_entry.c`. `secondary_startup` is provided elsewhere in the ARM bring-up path, and wakeup IPIs are sent through `arch_send_wakeup_ipi_mask()`.

## Risks
The code assumes logical-to-physical affinity mapping is valid and stable. It briefly publishes a NULL entry vector before programming the real target, so ordering between power-up, vector write, and IPI wakeup must remain intact. Hotplug success depends on the platform’s `wait_for_powerdown` implementation.

## Test/build signals
Build signal is the registration of `mcpm_smp_ops`; hotplug paths are conditional on `CONFIG_HOTPLUG_CPU`. Runtime diagnostics are limited to `pr_debug()` in the secondary boot path and whatever MCPM reports downstream.
