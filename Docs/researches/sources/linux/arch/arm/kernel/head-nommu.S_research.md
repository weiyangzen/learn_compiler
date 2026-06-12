# Research: sources/linux/arch/arm/kernel/head-nommu.S

## Purpose
Implements early startup for ARM NOMMU/MPU kernels, including primary and secondary CPU entry and PMSA/MPU programming.

## Important APIs/Data Structures
Exports `stext`, `secondary_startup`, `__after_proc_init`, `__setup_mpu`, `__setup_pmsa_v7`, `__setup_pmsa_v8`, and secondary MPU setup variants. Uses MPU register layout constants, `secondary_data`, and shared code from `head-common.S`.

## Control Flow
Primary entry initializes processor state, branches into `__mmap_switched`, and for SMP brings up secondaries through `secondary_startup`. `__after_proc_init` configures control registers and, when relevant, MAIR/MPU state. Dedicated setup routines program PMSA v7 or v8 regions from prebuilt region tables for primary and secondary CPUs.

## Dependencies
Depends on thread-info/ptrace offsets, CP15 or v7-M system registers, ARM MPU headers, and the shared early boot helpers included from `head-common.S`.

## Integration Points
Acts as the NOMMU counterpart to `head.S`, feeding later C initialization with a configured MPU rather than MMU translation tables.

## Risks
Region programming mistakes can leave memory inaccessible or overly permissive before the kernel proper runs. SMP secondary setup must match the primary’s MPU view or later execution diverges badly.

## Test/Build Signals
Successful boot on NOMMU/MPU systems and correct secondary CPU startup are the key runtime signals. Build success also confirms consistency with generated offsets.
