# Research: sources/linux/drivers/ntb/hw/idt/Kconfig

## Purpose
This Kconfig file defines the IDT PCIe-switch NTB hardware driver option and documents required pre-initialization for IDT switch NT functions.

## Important APIs/Data Structures
The key symbol is `NTB_IDT`, a tristate named "IDT PCIe-switch Non-Transparent Bridge support".

## Control Flow
When selected, `CONFIG_NTB_IDT` enables the IDT hardware driver build through the local Makefile. Kconfig also selects `HWMON`.

## Dependencies
`NTB_IDT` depends on `PCI` and selects `HWMON`. It is normally reached through the parent NTB hardware menu.

## Integration Points
This symbol drives `drivers/ntb/hw/idt/Makefile`, which builds `ntb_hw_idt.o`. The help text describes platform integration prerequisites: partition/port activation, NT-function BAR enabling, BAR aperture sizing, and pre-enumeration setup through EEPROM or BIOS/SMBus.

## Risks
The driver expects hardware to be initialized before Linux PCI enumeration; kernel PCI fixups are explicitly called out as insufficient for some BAR setup. Misconfigured switch partitions or BAR apertures can prevent the NT functions from appearing or make peer BAR assumptions invalid.

## Test/Build Signals
Kconfig tests should verify `NTB_IDT` visibility with PCI, automatic `HWMON` selection, and `ntb_hw_idt.o` build when enabled. Platform tests must confirm switch EEPROM/BIOS initialization before driver probe.
