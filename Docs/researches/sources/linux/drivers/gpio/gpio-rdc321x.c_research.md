# Research: sources/linux/drivers/gpio/gpio-rdc321x.c

## Purpose
`gpio-rdc321x.c` implements GPIO support for RDC321x southbridge GPIO registers accessed through PCI configuration space. It is a legacy platform driver using board/platform data rather than device tree.

## Important APIs/data structures
`struct rdc321x_gpio` stores a spinlock, the southbridge `pci_dev`, cached data registers for two 32-bit GPIO groups, register offsets for control and data, and the exported `gpio_chip`. Platform data is `struct rdc321x_gpio_pdata`, which supplies the southbridge PCI device pointer and `max_gpios`.

## Control flow
Probe requires platform data, allocates state, reads two named I/O resources (`gpio-reg1` and `gpio-reg2`), calculates control/data register offsets, fills the gpiochip callbacks, caches both data registers from PCI config space, and registers the chip. Reads write the cached data value back before reading the hardware register, then return the selected bit. Direction input and output both call `rdc_gpio_config()`, which sets the corresponding control bit and then writes an output value through the cached data register.

## Dependencies
The driver depends on platform-device registration by the RDC321x MFD layer, PCI config-space accessors, named I/O resources, gpiolib, and spinlock serialization. It includes `linux/mfd/rdc321x.h` for platform data.

## Integration points
The platform driver name and module alias are `rdc321x-gpio`. The chip uses static GPIO base 0 and `pdata->max_gpios`, so it integrates as a legacy fixed-number GPIO provider. It has no IRQ support.

## Risks
The code assumes platform data is present and correct. Cached `data_reg[]` may not exactly reflect firmware or BIOS state; the file comments describe this as only a best guess. Direction semantics are unusual because input configuration passes value `1` through the same helper used for output. PCI config access failures are converted with `pcibios_err_to_errno()`, so callers need to handle probe aborts from hardware access.

## Test/build signals
Build coverage requires the RDC321x MFD header and PCI/platform support. Runtime signals include successful named resource discovery, cached data-register reads, a `dev_info()` line reporting registered GPIO count, direction input/output calls on both 32-bit groups, and stable set/get behavior through PCI config space.
