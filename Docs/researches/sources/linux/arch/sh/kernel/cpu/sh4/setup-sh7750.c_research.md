# Research: sources/linux/arch/sh/kernel/cpu/sh4/setup-sh7750.c

## Purpose
This file provides platform-device and interrupt-controller setup for the SH7750/7751/7750R/7751R/7091 family, including RTC, SCI/SCIF, TMU timers, multiple DMA interrupt variants, PCI interrupts, and optional IRLM pin mode.

## Important APIs/data structures
- `rtc_device`, `sci_device`, `scif_device`, `tmu0_device`, `tmu1_device`: built-in platform devices.
- Several interrupt vector/group/priority tables and `DECLARE_INTC_DESC` instances: `intc_desc`, `intc_desc_dma4`, `intc_desc_dma8`, `intc_desc_tmu34`, `intc_desc_irlm`, `intc_desc_pci`.
- `sh7750_devices[]` and `sh7750_early_devices[]`: normal and early platform-device arrays.
- `plat_irq_setup()` and `plat_irq_setup_pins(int mode)`: variant-sensitive IRQ registration entry points.

## Control flow
- `sh7750_devices_setup()` conditionally registers SCI/SCIF devices based on `test_mode_pin(MODE_PIN2)` and then adds the common device array.
- `plat_early_device_setup()` mirrors that mode-pin logic for early serial device publication before adding RTC/TMU devices.
- `plat_irq_setup()` switches on CPU type and registers different combinations of interrupt-controller descriptors for SH7750, SH7751, SH7750R/SH7751R, and SH7091.
- `plat_irq_setup_pins()` optionally installs the IRLM descriptor when the requested mode asks for individual IRQ pins.

## Dependencies
- Platform bus and generic SH peripheral drivers.
- Raw mode-pin probing and CPU subtype information.
- SH interrupt-controller framework and a wide set of static register descriptions.

## Integration points
- Shared by many SH-4 subtypes through the makefile.
- Serial driver probe depends on the mode-pin decision choosing SCI versus SCIF wiring.
- PCI, DMA, timer, and external IRQ handling all depend on the correct descriptor set being registered.

## Risks
- This file contains variant-sensitive control flow and multiple overlapping INTC descriptors, making regression risk high.
- Mode-pin-dependent serial registration means behavior can vary across boards using the same kernel image.
- IRQ registration differences by CPU type are easy to break if subtype detection or descriptor composition changes.

## Test/build signals
- Build signal is successful compilation for all SH7750-family subtype configs.
- Runtime validation should cover serial mode-pin paths, timer interrupts, DMA interrupts, PCI interrupts, and IRLM pin mode where applicable.
- Regressions can appear as missing serial ports, dead IRQ lines, or CPU-specific boot failures.

