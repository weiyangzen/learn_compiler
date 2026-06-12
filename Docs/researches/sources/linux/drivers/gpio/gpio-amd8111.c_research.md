# Research: sources/linux/drivers/gpio/gpio-amd8111.c

## Purpose
This legacy driver exposes GPIO registers on AMD 8111 chipsets. It finds the PCI device manually, maps the PMBASE I/O region, and registers a 32-line GPIO chip.

## Important APIs/Data Structures
- `pci_tbl[]` lists supported AMD chipset PCI IDs for module autoload metadata.
- `struct amd_gpio` stores the global GPIO chip, PCI device reference, PMBASE, lock, and original register values.
- Register macros define mode, input, output, debounce, latch, and alternate-function fields.

## Control Flow
`amd_gpio_init()` scans PCI devices for a matching ID, reads PMBASE from config space, reserves the PM I/O range, initializes the global chip, and calls `gpiochip_add_data()`. GPIO request saves original register state and rejects alternate-function pins. Direction and set callbacks modify per-pin registers under a spinlock. Exit removes the chip and releases the PCI reference.

## Dependencies
The driver depends on PCI enumeration, I/O port resource management, gpiolib, spinlocks, and module init/exit rather than a bound `pci_driver`.

## Integration Points
It is selected by `CONFIG_GPIO_AMD8111`. The file intentionally does not register a PCI driver because another driver may bind the same PCI device.

## Risks
Global singleton state limits the driver to one active chipset instance. Manual PCI scanning and I/O reservation need careful cleanup. Request/free behavior must preserve original pin modes to avoid disturbing board firmware configuration.

## Test/Build Signals
Build coverage requires PCI and GPIO support. Runtime signals include finding a matching PCI ID, reading PMBASE, reserving `PMBASE_OFFSET` I/O ports, and registering 32 GPIOs.
