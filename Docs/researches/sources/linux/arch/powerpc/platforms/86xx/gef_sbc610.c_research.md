# Research: sources/linux/arch/powerpc/platforms/86xx/gef_sbc610.c

## Purpose
`sources/linux/arch/powerpc/platforms/86xx/gef_sbc610.c` is board support code for `gef_sbc610`. It assembles the machine descriptor, early interrupt setup, architecture setup, and any board-specific register or device-tree fixups needed before generic drivers can take over. Notable board-specific helpers include `gef_sbc610_get_pcb_rev`, `gef_sbc610_get_board_rev`, `gef_sbc610_get_fpga_rev`, `gef_sbc610_nec_fixup`, ....

## Important APIs/Data Structures
Key entry points are `gef_sbc610_init_irq`, `gef_sbc610_setup_arch`, `gef_sbc610_get_pcb_rev`, `gef_sbc610_get_board_rev`, `gef_sbc610_get_fpga_rev`, `gef_sbc610_show_cpuinfo`, `gef_sbc610_nec_fixup`, `define_machine`. Important local data structures include `device_node`, `seq_file`, `pci_dev`. The machine-descriptor surface is exposed through `gef_sbc610`. Prominent macros/constants are `DBG`. Direct header coupling is visible through includes such as `linux/stddef.h`, `linux/kernel.h`, `linux/pci.h`, `linux/kdev_t.h`, `linux/delay.h`, `linux/seq_file.h`, `linux/of.h`, `linux/of_address.h`, ....

## Control Flow
Build-time registration occurs through `machine_arch_initcall(gef_sbc610, mpc86xx_common_publish_devices)`. At boot, the matching machine descriptor `gef_sbc610` selects callbacks such as `setup_arch`, IRQ initialization, and optional PCI or CPU-info hooks. Board-local sequencing then relies on helpers like `gef_sbc610_get_pcb_rev`, `gef_sbc610_get_board_rev`, `gef_sbc610_get_fpga_rev`, `gef_sbc610_nec_fixup`, `define_machine` for board registers, pinmux changes, display routing, or PHY/PCI fixups.

## Dependencies
Compile-time dependencies include `linux/stddef.h`, `linux/kernel.h`, `linux/pci.h`, `linux/kdev_t.h`, `linux/delay.h`, `linux/seq_file.h`, `linux/of.h`, `linux/of_address.h`, `asm/time.h`, `asm/machdep.h`, .... Visible config gates include `CONFIG_MMIO_NVRAM`, `CONFIG_PCI`, `CONFIG_SMP`. Device-tree bindings or compatible strings referenced directly include `gef,fpga-pic`, `gef,fpga-regs`, `gef,sbc610`.

## Integration Points
It integrates through the PowerPC machine descriptor layer `gef_sbc610` and through init registrations `machine_arch_initcall(gef_sbc610, mpc86xx_common_publish_devices)`.

## Risks
This code runs very early or touches privileged hardware state, so mistakes usually fail as hangs, lost interrupts, bad CPU bring-up, inaccessible flash, or devices that never probe. The main risks are hard-coded register sequencing, strong assumptions about device-tree layout, and limited recovery once a board-specific initialization step has partially completed.

## Test/Build Signals
Relevant compile-time gates include `CONFIG_MMIO_NVRAM`, `CONFIG_PCI`, `CONFIG_SMP`. Runtime presence is signaled by registrations such as `machine_arch_initcall(gef_sbc610, mpc86xx_common_publish_devices)`. There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.
