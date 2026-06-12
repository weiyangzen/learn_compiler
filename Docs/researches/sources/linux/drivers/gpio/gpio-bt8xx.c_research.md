# Research: sources/linux/drivers/gpio/gpio-bt8xx.c

## Purpose
PCI GPIO driver that repurposes Brooktree BT848/BT849/BT878/BT879 framegrabber GPIO registers as a 24-line GPIO controller.

## Important APIs and Data Structures
`struct bt8xxgpio` stores the PCI device, MMIO base, spinlock, gpiochip, and suspend snapshots. GPIO callbacks implement direction, get, set, and output setup. The module parameter `gpiobase` controls static or dynamic base numbering.

## Control Flow
`bt8xxgpio_probe()` enables the PCI device, requests BAR0 memory, maps registers, disables interrupts and DMA-related GPIO state, initializes the gpiochip, and registers it with `gpiochip_add_data()`. GPIO operations use the BT848 `GPIO_DATA` and `GPIO_OUT_EN` registers under spinlock. Suspend saves output-enable and data state, masks interrupts, clears status, and disables outputs. Resume restores GPIO setup and output data masked by saved output enables.

## Dependencies
Depends on PCI core, GPIO core, spinlocks, and BT848 register definitions included from the media bt8xx header. It uses raw `readl()` and `writel()` access to the device MMIO window.

## Integration Points
Registered as a `pci_driver` named `bt8xxgpio` with a PCI ID table for Brooktree devices. It does not provide irqchip support; integration is GPIO-only.

## Risks
The driver intentionally "abuses" multimedia hardware as GPIO, so it disables BT848 interrupts and GPIO DMA state and may conflict with normal media use of the same device. `set` writes output values without checking direction. The fixed 0x1000 ioremap size assumes the needed BT848 registers are present in that range.

## Test and Build Signals
Build requires PCI and GPIO support plus the bt8xx media header. Runtime smoke tests are PCI probe success, `gpiochip_add_data()` success, GPIO direction/value reads, and suspend/resume preservation of output state.
