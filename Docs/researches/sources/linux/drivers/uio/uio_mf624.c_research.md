# Research: sources/linux/drivers/uio/uio_mf624.c

## Purpose
This file is a UIO PCI driver for the Humusoft MF624 data-acquisition card. It exposes selected PCI BARs and maps ADC/counter interrupts into UIO events.

## Important APIs and Data Structures
The PCI ID table matches vendor `0x186c` and device `0x0624`. `enum mf624_interrupt_source` identifies ADC, counter 4, or all interrupt sources. Helpers `mf624_enable_interrupt()`, `mf624_disable_interrupt()`, `mf624_irq_handler()`, `mf624_irqcontrol()`, and `mf624_setup_mem()` manage interrupt state and BAR mapping. Probe fills three `struct uio_mem` entries.

## Control Flow
Probe allocates UIO info, enables PCI, requests regions, sets name/version, maps BAR0 for chipset/interrupt/status registers, BAR2 for ADC/DAC/DIO, and BAR4 for counter/timer, then registers the UIO device with a shared IRQ handler and irqcontrol callback. The handler checks enabled and status bits for ADC and counter 4, disables the source that fired, and returns `IRQ_HANDLED`. Userspace re-enables interrupts by writing to the UIO device, which invokes `mf624_irqcontrol()`. Remove disables all interrupts, unregisters UIO, releases PCI resources, disables the device, and unmaps all BARs.

## Dependencies
The driver depends on PCI, UIO core, MMIO accessors, shared IRQ handling, and MF624/PLX-style interrupt register layout.

## Integration Points
It registers PCI driver `mf624`. UIO core exposes three physical memory maps and the IRQ event stream. Userspace is responsible for device-specific ADC/counter acknowledgment and uses UIO write-based irqcontrol for re-enable.

## Risks
The driver notes that the datasheet BAR description is unreliable and hard-codes BAR0/BAR2/BAR4. Interrupt source handling disables individual sources but does not acknowledge device-level causes beyond register writes; userspace must complete that work. `mf624_irqcontrol()` silently ignores values other than 0 or 1.

## Test and Build Signals
Build requires `CONFIG_UIO_MF624`, PCI, and UIO core. Runtime signals include three valid UIO maps with correct offsets/sizes, shared IRQ events for ADC and counter 4, interrupt disable after event, re-enable via UIO write, and clean removal with all BARs unmapped.
