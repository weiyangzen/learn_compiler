# Research: sources/linux/drivers/gpio/gpio-ml-ioh.c

## Purpose
This PCI driver supports the OKI/Rohm ML-IOH GPIO controller. It exposes eight GPIO banks with different line counts, implements per-bank GPIO operations, provides child IRQ handling through generic irq chips, and saves/restores registers across suspend.

## Important APIs/Data Structures
`struct ioh_regs` models the controller register layout with eight `ioh_reg_comn` banks, selection registers, and reset. `struct ioh_gpio` represents one bank and stores MMIO pointers, a GPIO chip, saved register state, bank index, IRQ base, and spinlock. `num_ports[]` defines each bank's width.

## Control Flow
`ioh_gpio_probe()` enables the PCI device, maps BAR1, allocates eight `ioh_gpio` structures, initializes and registers one gpiochip per bank, allocates a Linux IRQ range per bank, initializes a generic irq chip for each range, and requests the shared PCI IRQ. GPIO set and direction operations update `po` and `pm` under the bank spinlock. The parent handler scans all eight status registers, clears pending bits, and dispatches child IRQs. Suspend saves each bank's data, direction, interrupt, mask, mode, and select registers; resume toggles soft reset and restores them.

## Dependencies
The driver depends on PCI managed MMIO mapping, gpiolib, generic irq chip helpers, interrupt APIs, and PM sleep ops. It matches `PCI_VENDOR_ID_ROHM, 0x802E`.

## Integration Points
Each bank is an independent dynamic-base gpiochip with `to_irq` returning `chip->irq_base + offset`. Generic irq chips are allocated with `handle_simple_irq` and callbacks for mask, unmask, enable, disable, and trigger type configuration. The shared parent IRQ is requested with `IRQF_SHARED`.

## Risks
The parent handler increments through the contiguous eight-element private array and assumes the saved pointer is to bank 0. `ioh_irq_type()` uses absolute Linux IRQ arithmetic relative to `irq_base`, so incorrect descriptor allocation or offset assumptions would break trigger programming. Suspend/resume register save loops also rely on contiguous bank storage. The driver masks direction bits to the bank width before writing, which is necessary but easy to disturb.

## Test/Build Signals
Build with PCI, gpiolib, generic irq chip, and PM support. Runtime signs include eight registered GPIO chips with widths `{6,12,16,16,15,16,16,12}`, successful shared IRQ request, correct edge/level interrupt delivery, and register state preservation across suspend/resume.
