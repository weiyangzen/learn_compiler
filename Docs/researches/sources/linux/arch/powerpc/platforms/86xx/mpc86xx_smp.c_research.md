# Research: sources/linux/arch/powerpc/platforms/86xx/mpc86xx_smp.c

## Purpose
`sources/linux/arch/powerpc/platforms/86xx/mpc86xx_smp.c` implements the SMP bring-up and secondary CPU management path for its platform family. It handles timebase synchronization, release of secondary cores, optional hotplug or kexec coordination, and registration of the `smp_ops_t` hooks that generic PowerPC SMP code calls during CPU startup and teardown.

## Important APIs/Data Structures
Key entry points are `smp_86xx_release_core`, `smp_86xx_kick_cpu`, `smp_86xx_setup_cpu`, `mpc86xx_smp_init`. Important local data structures include `smp_ops_t`. Prominent macros/constants are `MCM_PORT_CONFIG_OFFSET`, `MPC86xx_MCM_OFFSET`, `MPC86xx_MCM_SIZE`. Direct header coupling is visible through includes such as `linux/stddef.h`, `linux/kernel.h`, `linux/init.h`, `linux/delay.h`, `linux/pgtable.h`, `asm/text-patching.h`, `asm/page.h`, `asm/pci-bridge.h`, ....

## Control Flow
The runtime path starts when platform setup calls the SMP initializer, which installs family-specific `smp_ops`. From there the generic SMP layer invokes helpers such as `smp_86xx_release_core`, `smp_86xx_kick_cpu`, `smp_86xx_setup_cpu`, `mpc86xx_smp_init` to release secondary CPUs, synchronize timebases, and handle hotplug or kexec transitions.

## Dependencies
Compile-time dependencies include `linux/stddef.h`, `linux/kernel.h`, `linux/init.h`, `linux/delay.h`, `linux/pgtable.h`, `asm/text-patching.h`, `asm/page.h`, `asm/pci-bridge.h`, `asm/mpic.h`, `asm/cacheflush.h`, .... Visible config gates include `CONFIG_OFFSET`.

## Integration Points
It plugs into the generic PowerPC SMP framework by filling `smp_ops`, and it also depends on MPIC/GUTS/PMC helpers to manipulate reset state, timebase control, and inter-CPU interrupts.

## Risks
This code runs very early or touches privileged hardware state, so mistakes usually fail as hangs, lost interrupts, bad CPU bring-up, inaccessible flash, or devices that never probe. The main risks are hard-coded register sequencing, strong assumptions about device-tree layout, and limited recovery once a board-specific initialization step has partially completed.

## Test/Build Signals
Relevant compile-time gates include `CONFIG_OFFSET`. There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.
