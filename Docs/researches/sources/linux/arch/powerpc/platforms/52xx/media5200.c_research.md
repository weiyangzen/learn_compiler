# Research: sources/linux/arch/powerpc/platforms/52xx/media5200.c

## Purpose
This board file supports Media5200 systems by adding an FPGA-based cascaded interrupt controller on top of the normal MPC5200 PIC and applying a board-specific ATA pinmux change.

## Important APIs/Data Structures
`struct media5200_irq` holds FPGA register mapping, a lock, and an irq domain. `media5200_irq_chip` models the FPGA child-controller operations. The file exports no public symbols; integration happens through `define_machine(media5200_platform)`.

## Control Flow
`media5200_init_irq()` first initializes the base MPC52xx PIC, then finds the FPGA node, maps its registers, disables all FPGA IRQs, creates a linear irq domain, and installs `media5200_irq_cascade()` as the chained parent handler. The cascade handler masks the parent, reads enabled/pending bits, dispatches one child interrupt, then acknowledges and reenables the parent. Setup_arch maps common devices, configures XLB, and rewrites ATA-related GPIO port configuration.

## Dependencies
Depends on OF address/IRQ lookup, irq-domain APIs, the common MPC52xx PIC, and MPC52xx GPIO register definitions.

## Integration Points
The machine descriptor uses common MPC52xx PCI/device/restart hooks but overrides `.init_IRQ` to insert the FPGA controller layer.

## Risks
The cascade logic appears to read enable and status registers in opposite variable names, so understanding depends on FPGA register semantics. Failure to find the FPGA leaves PCI interrupts unavailable after an error log.

## Test/Build Signals
Build signals are proper registration of the machine descriptor and irq-domain use. Runtime indicators are FPGA mapping success, the cascade IRQ installation, and the explicit error saying PCI interrupts will not work if the FPGA is missing.
