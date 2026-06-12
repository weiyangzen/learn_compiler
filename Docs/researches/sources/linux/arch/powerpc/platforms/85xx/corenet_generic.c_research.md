# Research: sources/linux/arch/powerpc/platforms/85xx/corenet_generic.c

## Purpose
`sources/linux/arch/powerpc/platforms/85xx/corenet_generic.c` is board support code for `corenet_generic`. It assembles the machine descriptor, early interrupt setup, architecture setup, and any board-specific register or device-tree fixups needed before generic drivers can take over. Notable board-specific helpers include `corenet_gen_publish_devices`, `define_machine`.

## Important APIs/Data Structures
Key entry points are `corenet_gen_pic_init`, `corenet_gen_setup_arch`, `corenet_gen_publish_devices`, `corenet_generic_probe`, `define_machine`. Important local data structures include `mpic`, `of_device_id`, `smp_ops_t`. The machine-descriptor surface is exposed through `corenet_generic`. Direct header coupling is visible through includes such as `linux/kernel.h`, `linux/pci.h`, `linux/kdev_t.h`, `linux/delay.h`, `linux/interrupt.h`, `linux/pgtable.h`, `asm/time.h`, `asm/machdep.h`, ....

## Control Flow
Build-time registration occurs through `machine_arch_initcall(corenet_generic, corenet_gen_publish_devices)`. At boot, the matching machine descriptor `corenet_generic` selects callbacks such as `setup_arch`, IRQ initialization, and optional PCI or CPU-info hooks. Board-local sequencing then relies on helpers like `corenet_gen_publish_devices`, `define_machine` for board registers, pinmux changes, display routing, or PHY/PCI fixups.

## Dependencies
Compile-time dependencies include `linux/kernel.h`, `linux/pci.h`, `linux/kdev_t.h`, `linux/delay.h`, `linux/interrupt.h`, `linux/pgtable.h`, `asm/time.h`, `asm/machdep.h`, `asm/pci-bridge.h`, `asm/ppc-pci.h`, .... Visible config gates include `CONFIG_HOTPLUG_CPU`, `CONFIG_KEXEC_CORE`, `CONFIG_PCI`, `CONFIG_SMP`. Device-tree bindings or compatible strings referenced directly include `simple-bus`, `fsl,fpga-ngpixis`, `fsl,fpga-qixis`, `fsl,srio`, `fsl,p4080-pcie`, `fsl,qoriq-pcie-v2.2`, `fsl,qoriq-pcie-v2.3`, `fsl,qoriq-pcie-v2.4`, ....

## Integration Points
It integrates through the PowerPC machine descriptor layer `corenet_generic` and through init registrations `machine_arch_initcall(corenet_generic, corenet_gen_publish_devices)`.

## Risks
This code runs very early or touches privileged hardware state, so mistakes usually fail as hangs, lost interrupts, bad CPU bring-up, inaccessible flash, or devices that never probe. The main risks are hard-coded register sequencing, strong assumptions about device-tree layout, and limited recovery once a board-specific initialization step has partially completed.

## Test/Build Signals
Relevant compile-time gates include `CONFIG_HOTPLUG_CPU`, `CONFIG_KEXEC_CORE`, `CONFIG_PCI`, `CONFIG_SMP`. Runtime presence is signaled by registrations such as `machine_arch_initcall(corenet_generic, corenet_gen_publish_devices)`. There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.
