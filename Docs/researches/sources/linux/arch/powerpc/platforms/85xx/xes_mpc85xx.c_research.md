# Research: sources/linux/arch/powerpc/platforms/85xx/xes_mpc85xx.c

## Purpose
`sources/linux/arch/powerpc/platforms/85xx/xes_mpc85xx.c` is board support code for `xes_mpc8572`, `xes_mpc8548`, `xes_mpc8540`. It assembles the machine descriptor, early interrupt setup, architecture setup, and any board-specific register or device-tree fixups needed before generic drivers can take over. Notable board-specific helpers include `xes_mpc85xx_configure_l2`, `xes_mpc85xx_fixups`, `define_machine`.

## Important APIs/Data Structures
Key entry points are `xes_mpc85xx_pic_init`, `xes_mpc85xx_configure_l2`, `xes_mpc85xx_fixups`, `xes_mpc85xx_setup_arch`, `define_machine`. Important local data structures include `mpic`, `device_node`, `resource`. The machine-descriptor surface is exposed through `xes_mpc8572`, `xes_mpc8548`, `xes_mpc8540`. Prominent macros/constants are `MPC85xx_L2CTL_L2E`, `MPC85xx_L2CTL_L2I`, `MPC85xx_L2CTL_L2SIZ_MASK`. Direct header coupling is visible through includes such as `linux/stddef.h`, `linux/kernel.h`, `linux/pci.h`, `linux/kdev_t.h`, `linux/delay.h`, `linux/seq_file.h`, `linux/interrupt.h`, `linux/of.h`, ....

## Control Flow
Build-time registration occurs through `machine_arch_initcall(xes_mpc8572, mpc85xx_common_publish_devices)`, `machine_arch_initcall(xes_mpc8548, mpc85xx_common_publish_devices)`, `machine_arch_initcall(xes_mpc8540, mpc85xx_common_publish_devices)`. At boot, the matching machine descriptor `xes_mpc8572`, `xes_mpc8548`, `xes_mpc8540` selects callbacks such as `setup_arch`, IRQ initialization, and optional PCI or CPU-info hooks. Board-local sequencing then relies on helpers like `xes_mpc85xx_configure_l2`, `xes_mpc85xx_fixups`, `define_machine` for board registers, pinmux changes, display routing, or PHY/PCI fixups.

## Dependencies
Compile-time dependencies include `linux/stddef.h`, `linux/kernel.h`, `linux/pci.h`, `linux/kdev_t.h`, `linux/delay.h`, `linux/seq_file.h`, `linux/interrupt.h`, `linux/of.h`, `linux/of_address.h`, `asm/time.h`, .... Visible config gates include `CONFIG_PCI`. Device-tree bindings or compatible strings referenced directly include `fsl,mpc8548-l2-cache-controller`, `fsl,mpc8540-l2-cache-controller`, `fsl,mpc8560-l2-cache-controller`, `xes,`, `xes,MPC8572`, `xes,MPC8548`, `xes,MPC8540`.

## Integration Points
It integrates through the PowerPC machine descriptor layer `xes_mpc8572`, `xes_mpc8548`, `xes_mpc8540` and through init registrations `machine_arch_initcall(xes_mpc8572, mpc85xx_common_publish_devices)`, `machine_arch_initcall(xes_mpc8548, mpc85xx_common_publish_devices)`, `machine_arch_initcall(xes_mpc8540, mpc85xx_common_publish_devices)`.

## Risks
This code runs very early or touches privileged hardware state, so mistakes usually fail as hangs, lost interrupts, bad CPU bring-up, inaccessible flash, or devices that never probe. The main risks are hard-coded register sequencing, strong assumptions about device-tree layout, and limited recovery once a board-specific initialization step has partially completed.

## Test/Build Signals
Relevant compile-time gates include `CONFIG_PCI`. Runtime presence is signaled by registrations such as `machine_arch_initcall(xes_mpc8572, mpc85xx_common_publish_devices)`, `machine_arch_initcall(xes_mpc8548, mpc85xx_common_publish_devices)`, `machine_arch_initcall(xes_mpc8540, mpc85xx_common_publish_devices)`. There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.
