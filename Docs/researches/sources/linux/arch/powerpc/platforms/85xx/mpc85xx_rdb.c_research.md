# Research: sources/linux/arch/powerpc/platforms/85xx/mpc85xx_rdb.c

## Purpose
`sources/linux/arch/powerpc/platforms/85xx/mpc85xx_rdb.c` is board support code for `p1020_rdb`, `p1021_rdb_pc`, `p1025_rdb`, `p1020_mbg_pc`, .... It assembles the machine descriptor, early interrupt setup, architecture setup, and any board-specific register or device-tree fixups needed before generic drivers can take over. Notable board-specific helpers include `define_machine`.

## Important APIs/Data Structures
Key entry points are `mpc85xx_rdb_pic_init`, `mpc85xx_rdb_setup_arch`, `define_machine`. Important local data structures include `mpic`, `device_node`, `ccsr_guts`. The machine-descriptor surface is exposed through `p1020_rdb`, `p1021_rdb_pc`, `p1025_rdb`, `p1020_mbg_pc`, `p1020_utm_pc`, `p1020_rdb_pc`, .... Direct header coupling is visible through includes such as `linux/stddef.h`, `linux/kernel.h`, `linux/pci.h`, `linux/kdev_t.h`, `linux/delay.h`, `linux/seq_file.h`, `linux/interrupt.h`, `linux/of.h`, ....

## Control Flow
Build-time registration occurs through `machine_arch_initcall(p1020_mbg_pc, mpc85xx_common_publish_devices)`, `machine_arch_initcall(p1020_rdb, mpc85xx_common_publish_devices)`, `machine_arch_initcall(p1020_rdb_pc, mpc85xx_common_publish_devices)`, `machine_arch_initcall(p1020_rdb_pd, mpc85xx_common_publish_devices)`, `machine_arch_initcall(p1020_utm_pc, mpc85xx_common_publish_devices)`, `machine_arch_initcall(p1021_rdb_pc, mpc85xx_common_publish_devices)`, .... At boot, the matching machine descriptor `p1020_rdb`, `p1021_rdb_pc`, `p1025_rdb`, `p1020_mbg_pc`, `p1020_utm_pc`, `p1020_rdb_pc`, ... selects callbacks such as `setup_arch`, IRQ initialization, and optional PCI or CPU-info hooks. Board-local sequencing then relies on helpers like `define_machine` for board registers, pinmux changes, display routing, or PHY/PCI fixups.

## Dependencies
Compile-time dependencies include `linux/stddef.h`, `linux/kernel.h`, `linux/pci.h`, `linux/kdev_t.h`, `linux/delay.h`, `linux/seq_file.h`, `linux/interrupt.h`, `linux/of.h`, `linux/of_address.h`, `linux/fsl/guts.h`, .... Visible config gates include `CONFIG_PCI`, `CONFIG_SERIAL_QE`, `CONFIG_UCC_GETH`. Device-tree bindings or compatible strings referenced directly include `fsl,MPC85XXRDB-CAMP`, `fsl,P1020RDB`, `fsl,P1021RDB-PC`, `fsl,P1025RDB`, `fsl,P1020MBG-PC`, `fsl,P1020UTM-PC`, `fsl,P1020RDB-PC`, `fsl,P1020RDB-PD`, ....

## Integration Points
It integrates through the PowerPC machine descriptor layer `p1020_rdb`, `p1021_rdb_pc`, `p1025_rdb`, `p1020_mbg_pc`, `p1020_utm_pc`, `p1020_rdb_pc`, ... and through init registrations `machine_arch_initcall(p1020_mbg_pc, mpc85xx_common_publish_devices)`, `machine_arch_initcall(p1020_rdb, mpc85xx_common_publish_devices)`, `machine_arch_initcall(p1020_rdb_pc, mpc85xx_common_publish_devices)`, `machine_arch_initcall(p1020_rdb_pd, mpc85xx_common_publish_devices)`, `machine_arch_initcall(p1020_utm_pc, mpc85xx_common_publish_devices)`, `machine_arch_initcall(p1021_rdb_pc, mpc85xx_common_publish_devices)`, ....

## Risks
This code runs very early or touches privileged hardware state, so mistakes usually fail as hangs, lost interrupts, bad CPU bring-up, inaccessible flash, or devices that never probe. The main risks are hard-coded register sequencing, strong assumptions about device-tree layout, and limited recovery once a board-specific initialization step has partially completed.

## Test/Build Signals
Relevant compile-time gates include `CONFIG_PCI`, `CONFIG_SERIAL_QE`, `CONFIG_UCC_GETH`. Runtime presence is signaled by registrations such as `machine_arch_initcall(p1020_mbg_pc, mpc85xx_common_publish_devices)`, `machine_arch_initcall(p1020_rdb, mpc85xx_common_publish_devices)`, `machine_arch_initcall(p1020_rdb_pc, mpc85xx_common_publish_devices)`, `machine_arch_initcall(p1020_rdb_pd, mpc85xx_common_publish_devices)`, `machine_arch_initcall(p1020_utm_pc, mpc85xx_common_publish_devices)`, `machine_arch_initcall(p1021_rdb_pc, mpc85xx_common_publish_devices)`, .... There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.
