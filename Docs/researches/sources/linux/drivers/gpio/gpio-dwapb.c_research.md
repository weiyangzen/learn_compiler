# Research: sources/linux/drivers/gpio/gpio-dwapb.c

## Purpose
Synopsys DesignWare APB GPIO driver supporting up to four ports, generic GPIO operations, optional port A interrupts, ACPI/OF enumeration, clocks, reset, register-layout variants, debounce, and PM context save.

## Important APIs and Data Structures
`struct dwapb_gpio` owns the controller, clocks, reset, flags, and flexible array of ports. `struct dwapb_gpio_port` embeds `gpio_generic_chip`, optional IRQ parent info, and PM context. `dwapb_platform_data` and `dwapb_port_property` are built from child firmware nodes.

## Control Flow
Probe parses child nodes, deasserts reset, maps MMIO, enables optional bus/debounce clocks, records register variant flags, and adds each port. Each port uses generic GPIO with data, set, and direction registers computed from port index. Port A can configure a gpio irqchip. OF uses chained parent handlers; ACPI requests a shared parent IRQ and handles it as an MFD-style interrupt. IRQ handling reads status, dispatches child IRQs, and toggles polarity for both-edge emulation. Suspend saves per-port data/direction and port A IRQ registers, masks non-wake IRQs, and disables clocks; resume restores and clears spurious IRQs.

## Dependencies
Depends on platform firmware child nodes, OF/ACPI match data, optional resets, optional clocks, gpio generic, irqchip/gpiochip IRQ integration, and PM sleep.

## Integration Points
OF compatibles include `snps,dw-apb-gpio` and `apm,xgene-gpio-v2`; ACPI IDs include `HISI0181`, `APMC0D07`, `APMC0D81`, and `FUJI200A`. Child node `reg` selects port index, and `ngpios` or `snps,nr-gpios` selects width.

## Risks
Only port A has interrupt support. Register-offset variant conversion must match hardware. Both-edge interrupts are emulated by polarity toggling after dispatch. ACPI shared IRQ mode bypasses the gpiochip parent handler path. Debounce is a port A register-level feature.

## Test and Build Signals
Build requires GPIO generic, ACPI/OF helpers, reset, clk, and PM. Runtime tests should cover multi-port enumeration, both register layouts, ACPI shared IRQs, OF chained IRQs, debounce on port A, wake masking, and suspend/resume restoration.
