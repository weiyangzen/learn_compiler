# Research: sources/linux/drivers/misc/mchp_pci1xxxx/Kconfig

## Purpose
This Kconfig entry defines the Microchip PCI1XXXX GPIO plus OTP/EEPROM manager driver option.

## Important APIs/Data Structures
The symbol is `GP_PCI1XXXX`, a tristate option named "Microchip PCI1XXXX PCIe to GPIO Expander + OTP/EEPROM manager". It depends on `PCI`, `GPIOLIB`, and `NVMEM_SYSFS`, and selects `GPIOLIB_IRQCHIP` and `AUXILIARY_BUS`.

## Control Flow
There is no runtime flow in this file. Selecting the symbol controls whether the parent PCI driver, GPIO auxiliary driver, and OTP/EEPROM nvmem auxiliary driver are built in, built as modules, or omitted.

## Dependencies
The dependency set matches the runtime architecture: PCI discovery for the parent function, gpiolib and IRQ-chip support for the GPIO block, nvmem sysfs for OTP/EEPROM exposure, and the auxiliary bus for splitting one PCI function into logical child devices.

## Integration Points
The symbol is consumed by the same directory's Makefile, which builds `mchp_pci1xxxx_gp.o`, `mchp_pci1xxxx_gpio.o`, and `mchp_pci1xxxx_otpe2p.o`.

## Risks
Selecting this driver without the required subsystems is prevented by Kconfig. Because it selects auxiliary bus support, the build expects auxiliary driver infrastructure to be available.

## Test/Build Signals
Build signal is `CONFIG_GP_PCI1XXXX=y` or `m`. Runtime device support starts only when matching PCI IDs bind to the parent driver.
