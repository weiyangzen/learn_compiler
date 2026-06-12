# Research: sources/linux/arch/arm/mach-shmobile/platsmp-apmu.c

## Purpose
This file implements SMP, hotplug, and suspend support for Renesas SoCs that manage CPU power through an APMU block. It discovers per-CPU APMU resources from DT, installs boot hooks, powers CPUs on and off, and overrides suspend entry for APMU-managed standby.

## Important APIs/Data Structures
The central data structure is the `apmu_cpus[NR_CPUS]` array storing each CPU's mapped APMU register window and bit index. Important functions include `apmu_power_on()`, `apmu_power_off()`, `apmu_power_off_poll()`, `shmobile_smp_apmu_cpu_die()`, `shmobile_smp_apmu_enter_suspend()`, `apmu_parse_dt()`, `shmobile_smp_apmu_boot_secondary()`, and the exported CPU method registration `CPU_METHOD_OF_DECLARE(shmobile_smp_apmu, ...)`.

## Control Flow
During SMP preparation, the code installs the shared boot function, parses every `renesas,apmu` DT node that contains the boot CPU, maps per-CPU APMU resources, enables debug-reset controls, and invokes `rcar_gen2_pm_init()` to install reset vectors. Secondary boot registers `shmobile_boot_apmu` through `shmobile_smp_hook()` and then triggers `apmu_power_on()`, while hotplug and suspend paths request CoreStandby via APMU, disable CPU coherency/cache state, and re-enter through shared sleep or `cpu_suspend()`.

## Dependencies
It depends on DT CPU/APMU descriptions, low-level cache and CP15 helpers, `common.h` shared boot vector state, the Gen2 PM helper in `pm-rcar-gen2.c`, and generic ARM SMP/suspend infrastructure. APMU register layout and semantics are hard-coded through offsets and bit encodings.

## Integration Points
This file integrates the APMU assembly stub in `headsmp-apmu.S`, the shared dispatch path in `headsmp.S`, and Gen2 reset-vector installation from `pm-rcar-gen2.c`. It is the main SMP backend for `setup-rcar-gen2.c` builds selected through the CPU method declaration rather than a classic machine `.smp` pointer.

## Risks
This is a high-risk file because it mixes power controller semantics, coherency management, suspend, and hotplug. DT mismatches, incorrect cluster filtering, or bad low-power sequencing can leave CPUs unbootable or hung in standby with little diagnostic visibility.

## Test/Build Signals
Build signals include successful linkage of APMU, cache, and suspend helper symbols. Runtime validation requires secondary CPU boot, CPU hotplug, and suspend/resume on APMU-managed Gen2 systems to complete without stuck power-state polls.
