# Research: sources/linux/drivers/gpio/gpio-pci-idio-16.c

## Purpose
This driver binds ACCES PCI-IDIO-16 devices and delegates GPIO/IRQ behavior to the shared `gpio-idio-16` regmap helper.

## Important APIs/Data Structures
The file defines I/O-port `regmap_config` access tables for writable, readable, volatile, and precious registers. `idio_16_regmap_irqs` declares 16 edge-both IRQs for input lines GPIO 16-31. Probe builds `struct idio_16_regmap_config` with the parent device, regmap, IRQ metadata, PCI IRQ, and filter support.

## Control Flow
Probe enables the PCI device, maps BAR 2, initializes an MMIO regmap using the IDIO-16 register constraints, fills the shared helper configuration, and calls `devm_idio_16_regmap_register()`. All GPIO line layout and most operational behavior live in the imported helper namespace.

## Dependencies
The driver depends on PCI, regmap MMIO over I/O ports, IRQ support, and the local `gpio-idio-16.h` helper implementation exported under namespace `GPIO_IDIO_16`.

## Integration Points
It matches vendor/device `0x494F:0x0DC8`. Input IRQs are described in regmap-irq format and passed to the common IDIO-16 registration helper.

## Risks
Because the file is a thin wrapper, correctness depends heavily on the shared helper and register access table matching the hardware. Only input lines support IRQs; consumers expecting output-line IRQs will not get mappings. BAR index 2 is hard-coded.

## Test/Build Signals
Build requires the shared IDIO-16 helper and namespace import. Runtime signals include successful PCI enable, BAR 2 mapping, regmap initialization, helper registration, and edge-both IRQ delivery on GPIOs 16-31.
