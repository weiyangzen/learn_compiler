# Research: sources/linux/arch/powerpc/platforms/amigaone/setup.c

## Purpose
`sources/linux/arch/powerpc/platforms/amigaone/setup.c` is board support code for `amigaone`. It assembles the machine descriptor, early interrupt setup, architecture setup, and any board-specific register or device-tree fixups needed before generic drivers can take over. Notable board-specific helpers include `amigaone_add_bridge`, `amigaone_discover_phbs`, `amigaone_init_IRQ`, `request_isa_regions`, ....

## Important APIs/Data Structures
Key entry points are `amigaone_show_cpuinfo`, `amigaone_add_bridge`, `amigaone_setup_arch`, `amigaone_discover_phbs`, `amigaone_init_IRQ`, `request_isa_regions`, `amigaone_restart`, `amigaone_probe`, `define_machine`. Important local data structures include `seq_file`, `device_node`, `pci_controller`. The machine-descriptor surface is exposed through `amigaone`. Direct header coupling is visible through includes such as `linux/irqdomain.h`, `linux/kernel.h`, `linux/of.h`, `linux/of_address.h`, `linux/seq_file.h`, `generated/utsrelease.h`, `asm/machdep.h`, `asm/cputable.h`, ....

## Control Flow
Build-time registration occurs through `machine_device_initcall(amigaone, request_isa_regions)`. At boot, the matching machine descriptor `amigaone` selects callbacks such as `setup_arch`, IRQ initialization, and optional PCI or CPU-info hooks. Board-local sequencing then relies on helpers like `amigaone_add_bridge`, `amigaone_discover_phbs`, `amigaone_init_IRQ`, `request_isa_regions`, `define_machine` for board registers, pinmux changes, display routing, or PHY/PCI fixups.

## Dependencies
Compile-time dependencies include `linux/irqdomain.h`, `linux/kernel.h`, `linux/of.h`, `linux/of_address.h`, `linux/seq_file.h`, `generated/utsrelease.h`, `asm/machdep.h`, `asm/cputable.h`, `asm/pci-bridge.h`, `asm/i8259.h`, .... Device-tree bindings or compatible strings referenced directly include `mai-logic,articia-s`, `pnpPNP,000`, `eyetech,amigaone`.

## Integration Points
It integrates through the PowerPC machine descriptor layer `amigaone` and through init registrations `machine_device_initcall(amigaone, request_isa_regions)`.

## Risks
This code runs very early or touches privileged hardware state, so mistakes usually fail as hangs, lost interrupts, bad CPU bring-up, inaccessible flash, or devices that never probe. The main risks are hard-coded register sequencing, strong assumptions about device-tree layout, and limited recovery once a board-specific initialization step has partially completed.

## Test/Build Signals
Runtime presence is signaled by registrations such as `machine_device_initcall(amigaone, request_isa_regions)`. There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.
