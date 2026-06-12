# Research: sources/linux/drivers/gpio/gpio-novalake-events.c

## Purpose
This Intel Nova Lake ACPI driver exposes ACPI GPE block status/enable registers as GPIO interrupt lines, then signals firmware through a `_DSM` call to use exposed GPIO interrupt mode on subsequent boots.

## Important APIs/Data Structures
`struct nvl_gpio` holds a `gpio_chip`, I/O-port mapped GPE register base, raw spinlock, and GPE block size. `nvl_gpio_chip` provides `.get`; `nvl_gpio_irq_chip` provides ack, mask/unmask, and IRQ type handling. GPE status and enable registers are addressed with `GPE_STS_REG_OFFSET` and `GPE_EN_REG_OFFSET()`.

## Control Flow
Probe validates that the I/O resource length is nonzero, even, and no more than 0x20 bytes, maps it with `devm_ioport_map()`, requests a shared parent IRQ, sets up a gpio IRQ domain, registers the gpiochip, and finally calls `nvl_acpi_enable_gpe_mode()`. The parent IRQ loops through status bytes, intersects pending bits with enabled bits, and dispatches every set hwirq.

## Dependencies
The driver depends on ACPI platform enumeration (`INTC1114`), I/O port resources, the ACPI `_DSM` GUID interface, raw spinlocks, and GPIO/IRQ core helpers.

## Integration Points
It integrates with ACPI GPE firmware policy: installing the driver requests exposed GPIO mode through `_DSM`, but that mode takes effect after reboot. The gpiochip line count is derived from GPE block length using ACPI register layout rules.

## Risks
Uninstalling the driver while firmware is in exposed mode can leave GPEs unhandled until firmware falls back after two reboots, as documented in the source comment. `nvl_gpio_irq()` iterates `block_size` bytes while enable registers begin halfway through the block; careful interpretation of resource length is needed. IRQ type accepts edge or level and switches handlers without rejecting unsupported combinations.

## Test/Build Signals
Build requires ACPI, GPIO, IRQ, and I/O-port support. Runtime signals include successful `INTC1114` probe, valid GPE block length, functional shared IRQ dispatch, and successful `_DSM` evaluation.
