# Research: sources/linux/arch/mips/pci/pci-tx4938.c

## Purpose
This file is the TX4938 counterpart to the TX4927 PCI support helpers. It reports PCI and PCI1 clocking, optionally switches PCI0 to a 66 MHz-friendly divider, maps certain PCI1 slots to Ethernet IRQs, and sets up the PCI error interrupt.

## Important APIs/data structures
- `tx4938_report_pciclk()` and `tx4938_report_pci1clk()`: print and compute PCI0/PCI1 clock rates from hardware config.
- `tx4938_pciclk66_setup()`: enables PCI66 on the main controller and adjusts divider mode.
- `tx4938_pcic1_map_irq()`: platform-specific IRQ mapping for on-chip Ethernet functions hanging off PCI1.
- `tx4938_setup_pcierr_irq()`: requests the PCI error interrupt.

## Control flow
The report helpers read the TX4938 clock configuration registers, derive effective frequencies from `txx9_cpu_clock` or `txx9_gbus_clock`, and print the result. `tx4938_pciclk66_setup()` asserts the PCI66 bit and chooses the best matching divider mode for doubled PCI clocking when internal clocking is active. `tx4938_pcic1_map_irq()` checks whether the queried device belongs to `tx4938_pcic1ptr`; if so, it maps specific slots to ETH0 or ETH1 interrupts only when the corresponding board-config select bits are set. PCI error IRQ setup mirrors the TX4927 helper.

## Dependencies
- TX4938 register definitions, generic TXx9 helpers, and the shared `tx4927_pcierr_interrupt`.
- Linux IRQ request and kernel logging APIs.

## Integration points
- Expected to be called by TX4938 platform/board setup code around PCI initialization.
- `tx4938_pcic1_map_irq()` is a board-specific extension point for systems exposing Ethernet blocks through the second PCI controller.

## Risks
- IRQ mapping returns `0` for certain unmatched but controller-local slots and `-1` otherwise, so callers must distinguish “no mapped IRQ” from “not my controller.”
- Divider computations and clock-mode decisions are tightly bound to TX4938 register semantics.
- As with TX4927, direct register mutation lacks synchronization and robustness checks.

## Test/build signals
- Runtime `pr_info` output for both `PCIC` and `PCIC1` clocks confirms register decode paths.
- Ethernet IRQ mapping can be checked by comparing slot numbers against the board-select bits in `pcfg`.
- PCI error IRQ setup success or warning indicates whether bridge faults will be observable.
