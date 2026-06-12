# Research: sources/linux/arch/arm/mach-dove/pcie.c

## Purpose
This source file implements interrupt routing or irqchip integration for `mach-dove`.

## Important APIs/Data Structures
Primary routines: `dove_pcie_setup`, `pcie_valid_config`, `rc_pci_fixup`, `dove_pcie_scan_bus`, `dove_pcie_map_irq`, `add_pcie_port`, `dove_pcie_init`.
Named data structures: `pcie_port`, `resource`, `pci_sys_data`, `clk`.

## Control Flow
Runtime flow starts from an interrupt entry or irqdomain callback, decodes hardware status or firmware specifiers, maps them into Linux IRQ abstractions, and then chains handling into the parent or local interrupt logic.

## Dependencies
Direct code dependencies: `linux/kernel.h`, `linux/pci.h`, `linux/clk.h`, `video/vga.h`, `asm/mach/pci.h`, `asm/mach/arch.h`, `asm/setup.h`, `asm/delay.h`, `plat/pcie.h`, `plat/addr-map.h`, `irqs.h`, `bridge-regs.h`, and 1 more..
The file also depends on generic ARM machine infrastructure and sibling `mach-dove` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
Call-level integration surfaces include `dove_pcie_setup`, `pcie_valid_config`, `rc_pci_fixup`, `dove_pcie_scan_bus`, `dove_pcie_map_irq`, `add_pcie_port`, `dove_pcie_init` when those symbols are referenced from other files or callback tables.

## Risks
- Host bridge setup must match hardware windows and interrupt routing exactly or device enumeration and BAR access will malfunction.
- IRQ numbering and domain mapping bugs can surface as missing interrupts or wake events rather than obvious crashes.

## Test/Build Signals
Runtime signal: most of this code executes during early boot or board bring-up, so validation usually comes from successful kernel start-up on matching hardware or DTs.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
