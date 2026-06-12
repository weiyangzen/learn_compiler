# Research: sources/linux/arch/powerpc/platforms/85xx/stx_gp3.c

## Purpose
`sources/linux/arch/powerpc/platforms/85xx/stx_gp3.c` is board support code for `stx_gp3`. It assembles the machine descriptor, early interrupt setup, architecture setup, and any board-specific register or device-tree fixups needed before generic drivers can take over. Notable board-specific helpers include `define_machine`.

## Important APIs/Data Structures
Key entry points are `stx_gp3_pic_init`, `stx_gp3_setup_arch`, `stx_gp3_show_cpuinfo`, `define_machine`. Important local data structures include `mpic`, `seq_file`. The machine-descriptor surface is exposed through `stx_gp3`. Direct header coupling is visible through includes such as `linux/stddef.h`, `linux/kernel.h`, `linux/pci.h`, `linux/kdev_t.h`, `linux/delay.h`, `linux/seq_file.h`, `linux/of.h`, `asm/time.h`, ....

## Control Flow
Build-time registration occurs through `machine_arch_initcall(stx_gp3, mpc85xx_common_publish_devices)`. At boot, the matching machine descriptor `stx_gp3` selects callbacks such as `setup_arch`, IRQ initialization, and optional PCI or CPU-info hooks. Board-local sequencing then relies on helpers like `define_machine` for board registers, pinmux changes, display routing, or PHY/PCI fixups.

## Dependencies
Compile-time dependencies include `linux/stddef.h`, `linux/kernel.h`, `linux/pci.h`, `linux/kdev_t.h`, `linux/delay.h`, `linux/seq_file.h`, `linux/of.h`, `asm/time.h`, `asm/machdep.h`, `asm/pci-bridge.h`, .... Visible config gates include `CONFIG_CPM2`. Device-tree bindings or compatible strings referenced directly include `stx,gp3-8560`.

## Integration Points
It integrates through the PowerPC machine descriptor layer `stx_gp3` and through init registrations `machine_arch_initcall(stx_gp3, mpc85xx_common_publish_devices)`.

## Risks
This code runs very early or touches privileged hardware state, so mistakes usually fail as hangs, lost interrupts, bad CPU bring-up, inaccessible flash, or devices that never probe. The main risks are hard-coded register sequencing, strong assumptions about device-tree layout, and limited recovery once a board-specific initialization step has partially completed.

## Test/Build Signals
Relevant compile-time gates include `CONFIG_CPM2`. Runtime presence is signaled by registrations such as `machine_arch_initcall(stx_gp3, mpc85xx_common_publish_devices)`. There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.
