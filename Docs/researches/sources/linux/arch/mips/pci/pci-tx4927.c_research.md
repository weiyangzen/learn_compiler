# Research: sources/linux/arch/mips/pci/pci-tx4927.c

## Purpose
This file provides Toshiba TX4927 PCI clock reporting and PCI error IRQ setup helpers. It is support code rather than a full host bridge driver, focused on describing and adjusting the platform PCI clocking mode.

## Important APIs/data structures
- `tx4927_report_pciclk()`: reports whether PCI66 is active and computes the internal PCI clock rate from divider configuration.
- `tx4927_pciclk66_setup()`: asserts M66EN and updates divider mode to reach a 66 MHz-capable setting when possible.
- `tx4927_setup_pcierr_irq()`: requests the PCI error interrupt.

## Control flow
`tx4927_report_pciclk()` reads clock-control registers, prints whether PCI66 is enabled and whether the PCI clock is internal or external, computes the effective clock from `txx9_cpu_clock` and divider bits, and returns the frequency or `-1` when external. `tx4927_pciclk66_setup()` asserts the PCI66 bit, then if internal clocking is enabled it reads the current divider mode, chooses a faster valid divider, updates the config register, prints a debug trace, and returns the resulting frequency. `tx4927_setup_pcierr_irq()` simply requests the PCI error IRQ and warns if that fails.

## Dependencies
- TX4927 generic/platform register helpers and an external `tx4927_pcierr_interrupt` handler.
- Linux IRQ request and kernel logging APIs.

## Integration points
- Intended to be called by broader TX4927 board setup code during PCI bring-up.
- Error IRQ setup complements a separate PCI controller implementation that will surface bridge faults.

## Risks
- The code assumes specific divider encodings and internal clock availability bits; bad register values would yield incorrect reported frequencies.
- IRQ request failure is only logged, so error interrupts may be silently absent after boot.
- The functions manipulate clock-control registers directly without synchronization.

## Test/build signals
- Runtime `pr_info` output for `PCICLK` is the primary signal that the helper ran and decoded the current mode.
- Debug output from `tx4927_pciclk66_setup()` can help verify divider transitions when `pr_debug` is enabled.
- PCI error handling can be validated by confirming the IRQ request succeeds and faults are routed to the registered handler.
