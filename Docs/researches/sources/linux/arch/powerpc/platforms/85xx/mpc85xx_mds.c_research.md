# Research: sources/linux/arch/powerpc/platforms/85xx/mpc85xx_mds.c

## Purpose
`sources/linux/arch/powerpc/platforms/85xx/mpc85xx_mds.c` is board support code for `mpc8568_mds`, `mpc8569_mds`, `p1021_mds`. It assembles the machine descriptor, early interrupt setup, architecture setup, and any board-specific register or device-tree fixups needed before generic drivers can take over. Notable board-specific helpers include `mpc8568_fixup_125_clock`, `mpc8568_mds_phy_fixups`, `mpc85xx_mds_reset_ucc_phys`, `mpc85xx_mds_qe_init`, ....

## Important APIs/Data Structures
Key entry points are `mpc8568_fixup_125_clock`, `mpc8568_mds_phy_fixups`, `mpc85xx_mds_reset_ucc_phys`, `mpc85xx_mds_qe_init`, `board_fixups`, `mpc85xx_publish_devices`, `mpc85xx_mds_pic_init`, `define_machine`. Important local data structures include `phy_device`, `device_node`, `ccsr_guts`, `resource`, `mpic`. The machine-descriptor surface is exposed through `mpc8568_mds`, `mpc8569_mds`, `p1021_mds`. Prominent macros/constants are `MV88E1111_SCR`, `MV88E1111_SCR_125CLK`, `BCSR_UCC1_GETH_EN`, `BCSR_UCC2_GETH_EN`, `BCSR_UCC1_MODE_MSK`, `BCSR_UCC2_MODE_MSK`, `BCSR7_UCC12_GETHnRST`, `BCSR8_UEM_MARVELL_RST`, `BCSR_UCC_RGMII`, `BCSR_UCC_RTBI`, .... Direct header coupling is visible through includes such as `linux/stddef.h`, `linux/kernel.h`, `linux/init.h`, `linux/errno.h`, `linux/reboot.h`, `linux/pci.h`, `linux/kdev_t.h`, `linux/major.h`, ....

## Control Flow
Build-time registration occurs through `machine_arch_initcall(mpc8568_mds, board_fixups)`, `machine_arch_initcall(mpc8569_mds, board_fixups)`, `machine_arch_initcall(mpc8568_mds, mpc85xx_publish_devices)`, `machine_arch_initcall(mpc8569_mds, mpc85xx_publish_devices)`, `machine_arch_initcall(p1021_mds, mpc85xx_common_publish_devices)`. At boot, the matching machine descriptor `mpc8568_mds`, `mpc8569_mds`, `p1021_mds` selects callbacks such as `setup_arch`, IRQ initialization, and optional PCI or CPU-info hooks. Board-local sequencing then relies on helpers like `mpc8568_fixup_125_clock`, `mpc8568_mds_phy_fixups`, `mpc85xx_mds_reset_ucc_phys`, `mpc85xx_mds_qe_init`, `board_fixups`, ... for board registers, pinmux changes, display routing, or PHY/PCI fixups.

## Dependencies
Compile-time dependencies include `linux/stddef.h`, `linux/kernel.h`, `linux/init.h`, `linux/errno.h`, `linux/reboot.h`, `linux/pci.h`, `linux/kdev_t.h`, `linux/major.h`, `linux/console.h`, `linux/delay.h`, .... Visible config gates include `CONFIG_PCI`, `CONFIG_PHYLIB`, `CONFIG_QUICC_ENGINE`. Device-tree bindings or compatible strings referenced directly include `fsl,gianfar-mdio`, `fsl,ucc-mdio`, `fsl,MPC8569EMDS`, `fsl,P1021MDS`.

## Integration Points
It integrates through the PowerPC machine descriptor layer `mpc8568_mds`, `mpc8569_mds`, `p1021_mds` and through init registrations `machine_arch_initcall(mpc8568_mds, board_fixups)`, `machine_arch_initcall(mpc8569_mds, board_fixups)`, `machine_arch_initcall(mpc8568_mds, mpc85xx_publish_devices)`, `machine_arch_initcall(mpc8569_mds, mpc85xx_publish_devices)`, `machine_arch_initcall(p1021_mds, mpc85xx_common_publish_devices)`.

## Risks
This code runs very early or touches privileged hardware state, so mistakes usually fail as hangs, lost interrupts, bad CPU bring-up, inaccessible flash, or devices that never probe. The main risks are hard-coded register sequencing, strong assumptions about device-tree layout, and limited recovery once a board-specific initialization step has partially completed.

## Test/Build Signals
Relevant compile-time gates include `CONFIG_PCI`, `CONFIG_PHYLIB`, `CONFIG_QUICC_ENGINE`. Runtime presence is signaled by registrations such as `machine_arch_initcall(mpc8568_mds, board_fixups)`, `machine_arch_initcall(mpc8569_mds, board_fixups)`, `machine_arch_initcall(mpc8568_mds, mpc85xx_publish_devices)`, `machine_arch_initcall(mpc8569_mds, mpc85xx_publish_devices)`, `machine_arch_initcall(p1021_mds, mpc85xx_common_publish_devices)`. There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.
