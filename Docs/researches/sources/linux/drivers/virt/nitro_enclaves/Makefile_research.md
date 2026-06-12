# Research: sources/linux/drivers/virt/nitro_enclaves/Makefile

## Purpose
Builds the Nitro Enclaves lifetime-management driver.

## Important APIs/Data Structures
`obj-$(CONFIG_NITRO_ENCLAVES) += nitro_enclaves.o` creates the module/built-in target. `nitro_enclaves-y := ne_pci_dev.o ne_misc_dev.o` composes it from PCI transport and miscdevice logic.

## Control Flow
Kbuild links `ne_pci_dev.o` and `ne_misc_dev.o` into `nitro_enclaves.o` when enabled.

## Dependencies
Depends on `CONFIG_NITRO_ENCLAVES` and the corresponding source/header files in this directory.

## Integration Points
Connects the PCI driver and miscdevice state machine into one module.

## Risks
Object order puts PCI source before misc source; shared globals such as `ne_devs` must resolve across the composite module.

## Test/Build Signals
Build with `CONFIG_NITRO_ENCLAVES=m` should produce `nitro_enclaves.ko`; enabling the KUnit option should compile the included misc-device test.
