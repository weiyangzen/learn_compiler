# Research: sources/linux/arch/arm/mach-mv78xx0/pcie.c

## Purpose
This C file implements `mach-mv78xx0` platform support logic for ARM Linux. It provides machine initialization, SMP, power management, interrupt, timer, or board integration behavior that is selected by configuration and then reached through architecture registration hooks.

## Important APIs/Data Structures
- Key local interfaces: functions `mv78xx0_pcie_id()`, `mv78xx0_pcie_preinit()`, `mv78xx0_pcie_setup()`, `pcie_valid_config()`, `rc_pci_fixup()`, `pci_dev_for_each_resource()`, `mv78xx0_pcie_scan_bus()`, `add_pcie_port()`; data structures `struct pcie_port {`, `struct resource		res;`, `struct pcie_port *pp = pcie_port + i;`, `struct pcie_port *pp;`, `struct resource realio;`; macros/constants `MV78XX0_MBUS_PCIE_MEM_TARGET(port,`, `MV78XX0_MBUS_PCIE_MEM_ATTR(port,`, `MV78XX0_MBUS_PCIE_IO_TARGET(port,`, `MV78XX0_MBUS_PCIE_IO_ATTR(port,`
- External APIs surfaced by includes: `<linux/kernel.h>`, `<linux/pci.h>`, `<linux/mbus.h>`, `<video/vga.h>`, `<asm/irq.h>`, `<asm/mach/pci.h>`, `<plat/pcie.h>`, `"mv78xx0.h"`

## Control Flow
The main execution path centers on `mv78xx0_pcie_id()`, `mv78xx0_pcie_preinit()`, `mv78xx0_pcie_setup()`, `pcie_valid_config()`, `rc_pci_fixup()`, `pci_dev_for_each_resource()`. Most work is one-time machine setup or event-driven callbacks rather than a long-lived algorithmic pipeline.

## Dependencies
Direct dependencies visible in this file include `<linux/kernel.h>`, `<linux/pci.h>`, `<linux/mbus.h>`, `<video/vga.h>`, `<asm/irq.h>`, `<asm/mach/pci.h>`, `<plat/pcie.h>`, `"mv78xx0.h"`, `"common.h"`. These tie the machine code to ARM arch hooks, OF/device-tree helpers, MMIO accessors, and subsystem-specific helpers.

## Integration Points
Neighboring machine files consume helpers such as `mv78xx0_pcie_id()`, `mv78xx0_pcie_preinit()`, `mv78xx0_pcie_setup()`, `pcie_valid_config()`, `rc_pci_fixup()`, `pci_dev_for_each_resource()`.

## Risks
Key risks in this file involve machine-specific MMIO assumptions and device-tree/configuration coupling. Bugs here usually show up as early boot hangs, suspend/resume failures, lost interrupts, or hardware blocks that never initialize.

## Test/Build Signals
- No self-tests are defined in the file; validation depends on successful compile, link, and platform boot behavior on matching hardware
