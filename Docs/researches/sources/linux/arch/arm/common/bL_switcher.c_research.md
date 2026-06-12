# Research: sources/linux/arch/arm/common/bL_switcher.c

## Purpose
This file implements the ARM big.LITTLE cluster switcher core driver used on systems that can migrate a logical CPU between paired physical CPUs in different clusters. It manages activation, per-CPU switch threads, hotplug constraints, sysfs control, and the low-level MCPM-assisted handoff sequence.

## Important APIs/Data Structures
Important entry points are `bL_switch_request_cb()`, `bL_switcher_register_notifier()`, `bL_switcher_unregister_notifier()`, `bL_switcher_get_logical_index()`, `bL_switcher_trace_trigger()`, `bL_switcher_get_enabled()`, and `bL_switcher_put_enabled()`, several of which are exported. Core state lives in `bL_gic_id`, `bL_switcher_cpu_pairing`, `bL_switcher_cpu_original_cluster`, `bL_switcher_removed_logical_cpus`, and the per-CPU `struct bL_thread` array holding the kthread, waitqueue, requested cluster, and completion callback.

## Control Flow
Initialization starts in `late_initcall(bL_switcher_init)`, which requires MCPM support, registers CPU hotplug veto hooks, optionally auto-enables the switcher, and creates sysfs controls. Enabling the switcher notifies listeners, pairs CPUs across the two clusters in `bL_switcher_halve_cpus()`, offlines the unpaired logical CPUs, starts one `kswitcher_%d` thread per remaining logical CPU, and marks the facility active. A client request enters through `bL_switch_request_cb()`, stores the desired cluster in the target thread state, and wakes the per-CPU thread. The thread calls `bL_switch_to()`, which determines current and paired CPUs, powers up the inbound counterpart with MCPM, arranges an early SGI poke via the GIC, disables local interrupts, migrates SGI targeting, suspends the current CPU with `cpu_suspend()`, and resumes on the inbound CPU after `bL_switchpoint()` runs `bL_do_switch()` on an isolated stack. `bL_do_switch()` advertises a handshake location, releases the inbound CPU by setting its entry vector and issuing `sev()`, waits for the inbound side to confirm liveness, and then powers down the outbound CPU. Disable flow stops switcher threads, attempts to switch each logical CPU back to its original cluster, restores previously offlined CPUs, retriggers trace state, and emits disable notifications.

## Dependencies
The implementation depends heavily on ARM low-level infrastructure: `asm/mcpm.h` for cluster power transitions, `cpu_suspend()`/`cpu_resume`, GIC helpers in `linux/irqchip/arm-gic.h`, CPU PM notifiers, hotplug APIs, and SMP logical-to-physical CPU mapping. It also relies on tracepoints from `trace/events/power_cpu_migrate.h` and on sysfs when `CONFIG_SYSFS` is enabled.

## Integration Points
The file integrates with other kernel subsystems through exported APIs, the blocking notifier chain for enable/disable events, per-CPU hotplug state registration, and a sysfs directory `bL_switcher` with `active` and `trace_trigger` attributes. The dummy user-space interface in `bL_switcher_dummy_if.c` is a thin client of this core via `bL_switch_request()`.

## Risks
This is delicate concurrency and power-management code with architecture-specific assumptions. It only supports dual-cluster systems, rewrites logical CPU mappings at runtime, depends on correct GIC IDs, and calls `cpu_pm_enter()` twice in succession, which is unusual enough to warrant scrutiny. Failure paths after entering the critical zone are intentionally harsh, using `panic()` or `BUG()`, so latent integration bugs can become catastrophic. Hotplug and notifier interactions also raise risk because the switcher temporarily removes CPUs from the online set and forbids certain hotplug operations while active.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_BL_SWITCHER`, MCPM support, and optional sysfs enabled. Runtime validation requires actual big.LITTLE hardware that supports MCPM, exercising enable/disable, cluster-switch requests, CPU hotplug interactions, and tracepoint output around migrations; build-only testing is not enough for this code path.
