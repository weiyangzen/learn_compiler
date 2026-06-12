# Research: sources/linux/arch/powerpc/platforms/85xx/ge_imp3a.c

## Purpose
`sources/linux/arch/powerpc/platforms/85xx/ge_imp3a.c` is board support code for `ge_imp3a`. It assembles the machine descriptor, early interrupt setup, architecture setup, and any board-specific register or device-tree fixups needed before generic drivers can take over. Notable board-specific helpers include `ge_imp3a_pci_assign_primary`, `ge_imp3a_get_pcb_rev`, `ge_imp3a_get_board_rev`, `ge_imp3a_get_fpga_rev`, ....

## Important APIs/Data Structures
Key entry points are `ge_imp3a_pic_init`, `ge_imp3a_pci_assign_primary`, `ge_imp3a_setup_arch`, `ge_imp3a_get_pcb_rev`, `ge_imp3a_get_board_rev`, `ge_imp3a_get_fpga_rev`, `ge_imp3a_get_cpci_geo_addr`, `ge_imp3a_get_cpci_is_syscon`, `ge_imp3a_show_cpuinfo`, `define_machine`. Important local data structures include `mpic`, `device_node`, `resource`, `seq_file`. The machine-descriptor surface is exposed through `ge_imp3a`. Direct header coupling is visible through includes such as `linux/stddef.h`, `linux/kernel.h`, `linux/pci.h`, `linux/kdev_t.h`, `linux/delay.h`, `linux/seq_file.h`, `linux/interrupt.h`, `linux/of.h`, ....

## Control Flow
Build-time registration occurs through `machine_arch_initcall(ge_imp3a, mpc85xx_common_publish_devices)`. At boot, the matching machine descriptor `ge_imp3a` selects callbacks such as `setup_arch`, IRQ initialization, and optional PCI or CPU-info hooks. Board-local sequencing then relies on helpers like `ge_imp3a_pci_assign_primary`, `ge_imp3a_get_pcb_rev`, `ge_imp3a_get_board_rev`, `ge_imp3a_get_fpga_rev`, `ge_imp3a_get_cpci_geo_addr`, ... for board registers, pinmux changes, display routing, or PHY/PCI fixups.

## Dependencies
Compile-time dependencies include `linux/stddef.h`, `linux/kernel.h`, `linux/pci.h`, `linux/kdev_t.h`, `linux/delay.h`, `linux/seq_file.h`, `linux/interrupt.h`, `linux/of.h`, `linux/of_address.h`, `asm/time.h`, .... Visible config gates include `CONFIG_MMIO_NVRAM`, `CONFIG_PCI`. Device-tree bindings or compatible strings referenced directly include `fsl,MPC8572DS-CAMP`, `gef,fpga-pic-1.00`, `fsl,mpc8540-pci`, `fsl,mpc8548-pcie`, `fsl,p2020-pcie`, `ge,imp3a-fpga-regs`, `ge,IMP3A`.

## Integration Points
It integrates through the PowerPC machine descriptor layer `ge_imp3a` and through init registrations `machine_arch_initcall(ge_imp3a, mpc85xx_common_publish_devices)`.

## Risks
This code runs very early or touches privileged hardware state, so mistakes usually fail as hangs, lost interrupts, bad CPU bring-up, inaccessible flash, or devices that never probe. The main risks are hard-coded register sequencing, strong assumptions about device-tree layout, and limited recovery once a board-specific initialization step has partially completed.

## Test/Build Signals
Relevant compile-time gates include `CONFIG_MMIO_NVRAM`, `CONFIG_PCI`. Runtime presence is signaled by registrations such as `machine_arch_initcall(ge_imp3a, mpc85xx_common_publish_devices)`. There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.
