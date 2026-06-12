# Research: sources/linux/drivers/misc/mchp_pci1xxxx/Makefile

## Purpose
This Makefile wires the Microchip PCI1XXXX GP driver objects into the kernel build.

## Important APIs/Data Structures
It has one object rule: `obj-$(CONFIG_GP_PCI1XXXX) := mchp_pci1xxxx_gp.o mchp_pci1xxxx_gpio.o mchp_pci1xxxx_otpe2p.o`.

## Control Flow
There is no runtime control flow. At build time, enabling `CONFIG_GP_PCI1XXXX` compiles and links the PCI parent driver, GPIO auxiliary driver, and OTP/EEPROM auxiliary driver together under the same Kconfig selection.

## Dependencies
The object list assumes the dependencies declared in Kconfig: PCI, gpiolib, nvmem sysfs, gpiolib IRQ chip, and auxiliary bus.

## Integration Points
`mchp_pci1xxxx_gp.o` creates auxiliary devices whose names are matched by `mchp_pci1xxxx_gpio.o` and `mchp_pci1xxxx_otpe2p.o`. Keeping all three under one symbol ensures the parent and children are available together.

## Risks
The rule does not create a composite `-objs` module; it lists multiple objects directly under the same symbol. Packaging expectations should be checked in the surrounding kernel build if module splitting matters.

## Test/Build Signals
The expected build signal is generation of the three object files when `CONFIG_GP_PCI1XXXX` is enabled. Link or modpost failures would indicate missing subsystem dependencies or symbol mismatches.
