# Research: sources/linux/arch/arm/mach-omap2/cpuidle44xx.c

## Purpose
This file implements OMAP4+ cpuidle support for SMP-capable OMAP4 and OMAP5 systems. It coordinates per-CPU and MPUSS low-power states, handles coupled idle for OMAP4, and registers the appropriate cpuidle driver for the detected SoC family.

## Important APIs/Data Structures
The key data structure is `struct idle_statedata`, storing CPU, MPU logic, and MPU power states plus a vote counter. `omap4_idle_data[]` and `omap5_idle_data[]` define the allowed idle-state tables. The file exports `omap4_idle_init()` and defines `omap4_idle_driver` and `omap5_idle_driver`. Global state includes `cpu_pd[]`, `cpu_clkdm[]`, `abort_barrier`, `cpu_done[]`, and the `mpu_lock`.

## Control Flow
`omap_enter_idle_simple()` performs a plain WFI for the shallow state. `omap_enter_idle_smp()` coordinates MPUSS state votes under a spinlock for OMAP5-style independent CPU retention states. `omap_enter_idle_coupled()` handles the more complex OMAP4 coupled-idle flow: CPU0 may wait for CPU1 to enter off, the code enables tick broadcast, enters CPU PM and optionally cluster PM, programs MPUSS retention or off states, calls `omap4_enter_lowpower()`, wakes CPU1 when needed, and unwinds notifier state on exit. `omap4_idle_init()` picks the state table and driver, resolves powerdomains and clockdomains, and registers the driver with cpuidle.

## Dependencies
It depends on cpuidle, CPU PM, tick broadcast, OMAP PM helpers, PRM support, `clockdomain`, `common`, and `soc` helpers. It also uses GIC-specific helpers declared through `common.h` when working around ROM SMP boot errata.

## Integration Points
The file plugs directly into the Linux cpuidle framework and relies on OMAP powerdomain or clockdomain layers for state programming. CPU PM and cluster PM notifiers are critical integration points for saving or restoring per-CPU and interrupt-controller state during deep idle.

## Risks
This file contains delicate SMP sequencing. The CPU0 wait loop for CPU1 off, the coupled barrier, and the GIC erratum workaround are all sensitive to timing and wake races. Behavior also differs materially between OMAP4 and OMAP5, so changes must respect both models.

## Test/Build Signals
Build signals are successful cpuidle registration and resolution of required powerdomains or clockdomains. Runtime signals are correct shallow and deep idle transitions on dual-core systems, no hangs in coupled idle, and correct wakeup behavior under the documented ROM or GIC errata paths.
