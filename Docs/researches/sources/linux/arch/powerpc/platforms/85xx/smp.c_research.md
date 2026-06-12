# Research: sources/linux/arch/powerpc/platforms/85xx/smp.c

## Purpose
`sources/linux/arch/powerpc/platforms/85xx/smp.c` implements the SMP bring-up and secondary CPU management path for its platform family. It handles timebase synchronization, release of secondary cores, optional hotplug or kexec coordination, and registration of the `smp_ops_t` hooks that generic PowerPC SMP code calls during CPU startup and teardown.

## Important APIs/Data Structures
Key entry points are `mpc85xx_give_timebase`, `mpc85xx_take_timebase`, `smp_85xx_cpu_offline_self`, `qoriq_cpu_kill`, `flush_spin_table`, `read_spin_table_addr_l`, `wake_hw_thread`, `smp_85xx_start_cpu`, `smp_85xx_kick_cpu`, `mpc85xx_smp_kexec_cpu_down`, .... Important local data structures include `epapr_spin_table`, `device_node`, `smp_ops_t`, `kimage`. Direct header coupling is visible through includes such as `linux/stddef.h`, `linux/kernel.h`, `linux/sched/hotplug.h`, `linux/init.h`, `linux/delay.h`, `linux/of.h`, `linux/kexec.h`, `linux/highmem.h`, ....

## Control Flow
The runtime path starts when platform setup calls the SMP initializer, which installs family-specific `smp_ops`. From there the generic SMP layer invokes helpers such as `mpc85xx_give_timebase`, `mpc85xx_take_timebase`, `smp_85xx_cpu_offline_self`, `qoriq_cpu_kill`, `flush_spin_table`, `read_spin_table_addr_l`, `wake_hw_thread`, `smp_85xx_start_cpu`, ... to release secondary CPUs, synchronize timebases, and handle hotplug or kexec transitions.

## Dependencies
Compile-time dependencies include `linux/stddef.h`, `linux/kernel.h`, `linux/sched/hotplug.h`, `linux/init.h`, `linux/delay.h`, `linux/of.h`, `linux/kexec.h`, `linux/highmem.h`, `linux/cpu.h`, `linux/fsl/guts.h`, .... Visible config gates include `CONFIG_CRASH_DUMP`, `CONFIG_FSL_CORENET_RCPM`, `CONFIG_HOTPLUG_CPU`, `CONFIG_KEXEC_CORE`, `CONFIG_PHYS_ADDR_T_64BIT`, `CONFIG_PPC32`, `CONFIG_PPC64`.

## Integration Points
It plugs into the generic PowerPC SMP framework by filling `smp_ops`, and it also depends on MPIC/GUTS/PMC helpers to manipulate reset state, timebase control, and inter-CPU interrupts.

## Risks
This code runs very early or touches privileged hardware state, so mistakes usually fail as hangs, lost interrupts, bad CPU bring-up, inaccessible flash, or devices that never probe. The main risks are hard-coded register sequencing, strong assumptions about device-tree layout, and limited recovery once a board-specific initialization step has partially completed.

## Test/Build Signals
Relevant compile-time gates include `CONFIG_CRASH_DUMP`, `CONFIG_FSL_CORENET_RCPM`, `CONFIG_HOTPLUG_CPU`, `CONFIG_KEXEC_CORE`, `CONFIG_PHYS_ADDR_T_64BIT`, `CONFIG_PPC32`, `CONFIG_PPC64`. There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.
