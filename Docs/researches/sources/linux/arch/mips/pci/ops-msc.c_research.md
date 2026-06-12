# Research: sources/linux/arch/mips/pci/ops-msc.c

## Purpose
Provides PCI configuration-space access for the MSC01 PCI controller found on some MIPS boards.

## Important APIs/Data Structures
Exports `struct pci_ops msc_pci_ops`. The central helper `msc_pcibios_config_access` writes `MSC01_PCI_CFGADDR`, accesses `MSC01_PCI_CFGDATA`, and checks `MSC01_PCI_INTSTAT` for master/target aborts.

## Control Flow
Every access clears status bits, encodes bus/device/function/register into the MSC address register, performs the read or write, and then tests for aborts. Read and write wrappers validate alignment for 16- and 32-bit accesses and perform masking for sub-dword operations.

## Dependencies
Depends on MSC01 register macros from `<asm/mips-boards/msc01_pci.h>` and the generic `pci_ops` API.

## Integration Points
Acts as the low-level config backend for boards selecting `CONFIG_MIPS_MSC`. It integrates directly into generic PCI scanning and device config access.

## Risks
The controller only exposes 32-bit config-data transactions, so byte/word masking must stay correct. Like the other simple backends, mismanaged abort bits would convert absent devices into undefined reads.

## Test/Build Signals
Signals are successful compile/link for MSC targets and runtime config-space access that correctly distinguishes present and absent devices.
