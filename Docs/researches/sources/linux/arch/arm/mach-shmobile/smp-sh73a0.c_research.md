# Research: sources/linux/arch/arm/mach-shmobile/smp-sh73a0.c

## Purpose
This file implements the SH73A0-specific SMP backend. It publishes the shared reset vector through SYS/AP address-translation registers, wakes secondaries via the CPG block, and delegates coherency management to the shared SCU helper.

## Important APIs/Data Structures
Important functions are `sh73a0_boot_secondary()` and `sh73a0_smp_prepare_cpus()`, exported through `sh73a0_smp_ops`. Important constants define the CPG, SYSC, and AP register blocks and the SCU base.

## Control Flow
Preparation reserves boot-area memory, maps AP and SYSC registers, programs `APARMBAREA` and `SBAR` to point at `shmobile_boot_vector`, unmaps the blocks, and then calls `shmobile_smp_scu_prepare_cpus()`. Secondary boot maps the target CPU through `cpu_logical_map()` and chooses either wakeup (`WUPCR`) or reset (`SRESCR`) based on the CPU's current power-state field in `PSTR`.

## Dependencies
It depends on the shared SCU backend, the common assembly boot vector, MMIO helpers, and SH73A0-specific wake/reset register semantics. Hotplug support reuses common `shmobile_smp_scu_cpu_die()` and `shmobile_smp_scu_cpu_kill()`.

## Integration Points
This file is bound by `setup-sh73a0.c` and integrates SH73A0 reset/wakeup logic with the shared Renesas SMP design. It is structurally similar to `smp-r8a7779.c` but uses different wake sources.

## Risks
Choosing between wake and reset based on `PSTR` is hardware-specific and could fail if power-state encoding changes. As with other SMP bring-up files, mistakes only show up at runtime when secondaries fail to join.

## Test/Build Signals
Build success includes clean linkage with common SCU support and the machine descriptor. Runtime confirmation is successful secondary start and hotplug on SH73A0.
