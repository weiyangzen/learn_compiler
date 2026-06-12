# Research: sources/linux/drivers/misc/mchp_pci1xxxx/mchp_pci1xxxx_gpio.c

## Purpose
This auxiliary driver exposes the PCI1XXXX GPIO controller through gpiolib and provides IRQ, wake, pin configuration, suspend, and resume handling for 93 pins.

## Important APIs/Data Structures
`struct pci1xxxx_gpio` holds the auxiliary device, MMIO base, GPIO chip, locks, wake masks, IRQ base, and device revision. Register-offset macros derive banked GPIO, interrupt, debounce, pull, mode, and wake registers. The driver provides `gpio_chip` callbacks and an immutable `irq_chip`.

## Control Flow
Probe retrieves `gp_aux_data`, allocates state, requests/maps 0x800 bytes of MMIO, initializes a global GPIO configuration register, requests the parent IRQ, fills the `gpio_chip`, reads PCI revision, and registers the chip. GPIO direction/get/set functions manipulate input, output, and data registers under a spinlock. IRQ handling reads status per bank, clears bits, maps hwirqs, and calls `generic_handle_irq()`. Suspend programs wake masks and reset bits; resume clears wake state and restores global/reset controls.

## Dependencies
It depends on auxiliary bus, gpiolib, gpiolib IRQ chip helpers, PCI config access via the parent, threaded IRQs, raw/spin locks, and MMIO accessors.

## Integration Points
It binds to auxiliary name `mchp_pci1xxxx_gp.gp_gpio` created by the parent driver. Consumers see a normal dynamic-base GPIO controller with IRQ support.

## Risks
Interrupt type setup returns `true` rather than a conventional zero success code. Register updates are read-modify-write sequences and rely on locking for consistency. Wake mask state is software-maintained across suspend/resume.

## Test/Build Signals
Probe should register 93 GPIOs and a threaded IRQ. Functional signals include direction changes, pin config changes, interrupt delivery, and wake behavior across suspend/resume.
