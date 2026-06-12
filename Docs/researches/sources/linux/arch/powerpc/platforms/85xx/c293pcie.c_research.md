# Research: sources/linux/arch/powerpc/platforms/85xx/c293pcie.c

## Purpose
`sources/linux/arch/powerpc/platforms/85xx/c293pcie.c` is board support code for `c293_pcie`. It assembles the machine descriptor, early interrupt setup, architecture setup, and any board-specific register or device-tree fixups needed before generic drivers can take over. Notable board-specific helpers include `define_machine`.

## Important APIs/Data Structures
Key entry points are `c293_pcie_pic_init`, `c293_pcie_setup_arch`, `define_machine`. Important local data structures include `mpic`. The machine-descriptor surface is exposed through `c293_pcie`. Direct header coupling is visible through includes such as `linux/stddef.h`, `linux/kernel.h`, `linux/of.h`, `asm/machdep.h`, `asm/udbg.h`, `asm/mpic.h`, `sysdev/fsl_soc.h`, `sysdev/fsl_pci.h`, ....

## Control Flow
Build-time registration occurs through `machine_arch_initcall(c293_pcie, mpc85xx_common_publish_devices)`. At boot, the matching machine descriptor `c293_pcie` selects callbacks such as `setup_arch`, IRQ initialization, and optional PCI or CPU-info hooks. Board-local sequencing then relies on helpers like `define_machine` for board registers, pinmux changes, display routing, or PHY/PCI fixups.

## Dependencies
Compile-time dependencies include `linux/stddef.h`, `linux/kernel.h`, `linux/of.h`, `asm/machdep.h`, `asm/udbg.h`, `asm/mpic.h`, `sysdev/fsl_soc.h`, `sysdev/fsl_pci.h`, `mpc85xx.h`. Device-tree bindings or compatible strings referenced directly include `fsl,C293PCIE`.

## Integration Points
It integrates through the PowerPC machine descriptor layer `c293_pcie` and through init registrations `machine_arch_initcall(c293_pcie, mpc85xx_common_publish_devices)`.

## Risks
This code runs very early or touches privileged hardware state, so mistakes usually fail as hangs, lost interrupts, bad CPU bring-up, inaccessible flash, or devices that never probe. The main risks are hard-coded register sequencing, strong assumptions about device-tree layout, and limited recovery once a board-specific initialization step has partially completed.

## Test/Build Signals
Runtime presence is signaled by registrations such as `machine_arch_initcall(c293_pcie, mpc85xx_common_publish_devices)`. There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.
