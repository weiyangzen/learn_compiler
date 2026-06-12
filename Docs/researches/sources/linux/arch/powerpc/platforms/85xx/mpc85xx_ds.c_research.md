# Research: sources/linux/arch/powerpc/platforms/85xx/mpc85xx_ds.c

## Purpose
`sources/linux/arch/powerpc/platforms/85xx/mpc85xx_ds.c` is board support code for `mpc8544_ds`, `mpc8572_ds`. It assembles the machine descriptor, early interrupt setup, architecture setup, and any board-specific register or device-tree fixups needed before generic drivers can take over. Notable board-specific helpers include `define_machine`.

## Important APIs/Data Structures
Key entry points are `mpc85xx_ds_pic_init`, `mpc85xx_ds_setup_arch`, `define_machine`. Important local data structures include `mpic`. The machine-descriptor surface is exposed through `mpc8544_ds`, `mpc8572_ds`. Direct header coupling is visible through includes such as `linux/stddef.h`, `linux/kernel.h`, `linux/pci.h`, `linux/kdev_t.h`, `linux/delay.h`, `linux/seq_file.h`, `linux/interrupt.h`, `linux/of.h`, ....

## Control Flow
Build-time registration occurs through `machine_arch_initcall(mpc8544_ds, mpc85xx_common_publish_devices)`, `machine_arch_initcall(mpc8572_ds, mpc85xx_common_publish_devices)`. At boot, the matching machine descriptor `mpc8544_ds`, `mpc8572_ds` selects callbacks such as `setup_arch`, IRQ initialization, and optional PCI or CPU-info hooks. Board-local sequencing then relies on helpers like `define_machine` for board registers, pinmux changes, display routing, or PHY/PCI fixups.

## Dependencies
Compile-time dependencies include `linux/stddef.h`, `linux/kernel.h`, `linux/pci.h`, `linux/kdev_t.h`, `linux/delay.h`, `linux/seq_file.h`, `linux/interrupt.h`, `linux/of.h`, `linux/of_irq.h`, `asm/time.h`, .... Visible config gates include `CONFIG_PCI`. Device-tree bindings or compatible strings referenced directly include `fsl,MPC8572DS-CAMP`, `fsl,MPC8572DS`.

## Integration Points
It integrates through the PowerPC machine descriptor layer `mpc8544_ds`, `mpc8572_ds` and through init registrations `machine_arch_initcall(mpc8544_ds, mpc85xx_common_publish_devices)`, `machine_arch_initcall(mpc8572_ds, mpc85xx_common_publish_devices)`.

## Risks
This code runs very early or touches privileged hardware state, so mistakes usually fail as hangs, lost interrupts, bad CPU bring-up, inaccessible flash, or devices that never probe. The main risks are hard-coded register sequencing, strong assumptions about device-tree layout, and limited recovery once a board-specific initialization step has partially completed.

## Test/Build Signals
Relevant compile-time gates include `CONFIG_PCI`. Runtime presence is signaled by registrations such as `machine_arch_initcall(mpc8544_ds, mpc85xx_common_publish_devices)`, `machine_arch_initcall(mpc8572_ds, mpc85xx_common_publish_devices)`. There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.
