# Research: sources/linux/arch/powerpc/include/asm/tsi108_pci.h

## Purpose
Tsi108 PCI bridge register offsets and integration hooks for PCI setup and interrupt cascading. The header comment frames it as Register definitions.

## Important APIs/Data Structures
Key callable entry points include `tsi108_setup_pci`, `tsi108_pci_int_init`, `tsi108_irq_cascade`, `tsi108_clear_pci_cfg_error`. Important compile-time constants/macros include `_ASM_POWERPC_TSI108_PCI_H`, `TSI108_PCI_P2O_BAR0`, `TSI108_PCI_P2O_BAR0_UPPER`, `TSI108_PCI_P2O_BAR2`, `TSI108_PCI_P2O_BAR2_UPPER`, `TSI108_PCI_P2O_PAGE_SIZES`, `TSI108_PCI_PFAB_BAR0`, `TSI108_PCI_PFAB_BAR0_UPPER`. Its direct include surface ties it to `asm/tsi108.h`.

## Control Flow
This header is mostly declarative, so control flow lives in its consumers. They include the file, call helpers such as `tsi108_setup_pci`, `tsi108_pci_int_init`, `tsi108_irq_cascade`, `tsi108_clear_pci_cfg_error`, and use the macros and layouts here to decide the next low-level architecture step.

## Dependencies
Direct include dependencies are `asm/tsi108.h`.

## Integration Points
The visible integration points are the out-of-line helpers declared here, especially `tsi108_setup_pci`, `tsi108_pci_int_init`, `tsi108_irq_cascade`, `tsi108_clear_pci_cfg_error`, plus the subsystems that include this header for constants or layout definitions.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site.

## Test/Build Signals
The first build signal is a clean compile of the architecture objects that include this header. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `tsi108_setup_pci`, `tsi108_pci_int_init`, `tsi108_irq_cascade`, `tsi108_clear_pci_cfg_error`.
