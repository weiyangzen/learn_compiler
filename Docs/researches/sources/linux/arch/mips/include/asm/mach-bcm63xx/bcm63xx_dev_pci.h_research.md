# Research: sources/linux/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_pci.h

## Purpose
This header exposes the simple policy flag controlling whether BCM63xx PCI support is enabled.

## Important APIs/Data Structures
The only interface is the exported integer `bcm63xx_pci_enabled`.

## Control Flow
Board or platform setup determines whether PCI should be active, sets or inspects `bcm63xx_pci_enabled`, and downstream PCI setup code branches accordingly.

## Dependencies
The header is self-contained. It relies on separate implementation code to honor the flag during PCI setup.

## Integration Points
It integrates with board policy, PCI probing, and any code that must suppress PCI initialization on boards or CPUs where it is absent or undesirable.

## Risks
A bare global integer is easy to misuse and provides no synchronization or semantic detail. It is purely a coordination flag, so correctness depends on consistent interpretation across the machine code.

## Test/Build Signals
Build validation is trivial. Runtime signals are correct enable/disable behavior for PCI enumeration and resource setup.
