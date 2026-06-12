# Research: sources/linux/arch/arm/mach-shmobile/smp-emev2.c

## Purpose
This file implements the EMEV2-specific SMP operations on top of the shared SCU support. It installs the reset vector address where the ROM loader expects it and wakes secondary CPUs using the architecture IPI mechanism.

## Important APIs/Data Structures
Important functions are `emev2_boot_secondary()` and `emev2_smp_prepare_cpus()`, collected into the exported `emev2_smp_ops`. Constants `EMEV2_SCU_BASE`, `EMEV2_SMU_BASE`, and `SMU_GENERAL_REG0` capture the SoC-specific control points.

## Control Flow
Preparation maps the SMU block, writes the physical address of `shmobile_boot_vector` into the ROM-loader handoff register, unmaps the block, and then delegates to `shmobile_smp_scu_prepare_cpus()` to enable coherency and register common SCU support. Booting a secondary then simply sends a wakeup IPI to the logical target CPU.

## Dependencies
It depends on `headsmp.S` for the boot vector, `platsmp-scu.c` for common SCU support, and ARM SMP helpers like `arch_send_wakeup_ipi_mask()`. The logic also assumes the EMEV2 ROM loader honors the SMU general register handoff.

## Integration Points
This file is the EV2-specific glue beneath `setup-emev2.c`. It layers one SoC-specific reset-vector publication step onto the shared SCU machinery.

## Risks
If the ROM loader handoff register semantics change, secondaries may never execute the installed vector. The wakeup path also assumes the IPI mechanism is sufficient once SCU setup is done.

## Test/Build Signals
Build success requires linkage with the shared SCU and boot-vector symbols. Runtime confirmation is successful secondary CPU wakeup on EMEV2 platforms.
