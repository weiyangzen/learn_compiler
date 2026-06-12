# Research: sources/linux/arch/powerpc/platforms/85xx/mpc85xx_pm_ops.c

## Purpose
`sources/linux/arch/powerpc/platforms/85xx/mpc85xx_pm_ops.c` supplies the family-specific power-management hooks that the SMP code uses when CPUs are parked, resumed, or when the shared timebase is frozen. It primarily turns a GUTS register mapping into an `fsl_pm_ops` instance and makes that instance visible through the global `qoriq_pm_ops` pointer.

## Important APIs/Data Structures
Key entry points are `mpc85xx_irq_mask`, `mpc85xx_cpu_up_prepare`, `mpc85xx_setup_pmc`. Important local data structures include `ccsr_guts`, `of_device_id`, `fsl_pm_ops`, `device_node`. Prominent macros/constants are `pr_fmt`. Direct header coupling is visible through includes such as `linux/kernel.h`, `linux/of.h`, `linux/of_address.h`, `linux/fsl/guts.h`, `asm/io.h`, `asm/fsl_pm.h`, `smp.h`.

## Control Flow
Initialization runs through `mpc85xx_setup_pmc()`, which locates a compatible GUTS node, maps it, and assigns `qoriq_pm_ops`. Later CPU or SMP code calls the published hooks to freeze timebases or, when `CONFIG_FSL_PMC` is enabled, to enter CPU low-power state and prepare wakeup transitions.

## Dependencies
Compile-time dependencies include `linux/kernel.h`, `linux/of.h`, `linux/of_address.h`, `linux/fsl/guts.h`, `asm/io.h`, `asm/fsl_pm.h`, `smp.h`. Visible config gates include `CONFIG_FSL_PMC`. Device-tree bindings or compatible strings referenced directly include `fsl,mpc8572-guts`, `fsl,p1020-guts`, `fsl,p1021-guts`, `fsl,p1022-guts`, `fsl,p1023-guts`, `fsl,p2020-guts`, `fsl,bsc9132-guts`.

## Integration Points
Integration is visible through init hooks  and exported interfaces .

## Risks
This code runs very early or touches privileged hardware state, so mistakes usually fail as hangs, lost interrupts, bad CPU bring-up, inaccessible flash, or devices that never probe. The main risks are hard-coded register sequencing, strong assumptions about device-tree layout, and limited recovery once a board-specific initialization step has partially completed.

## Test/Build Signals
Relevant compile-time gates include `CONFIG_FSL_PMC`. There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.
