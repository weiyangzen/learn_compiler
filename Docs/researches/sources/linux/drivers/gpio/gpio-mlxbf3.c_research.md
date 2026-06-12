# Research: sources/linux/drivers/gpio/gpio-mlxbf3.c

## Purpose
This platform driver exposes NVIDIA BlueField-3 firmware GPIO blocks. It uses separate MMIO windows for data/interrupt state, cause registers, set operations, and clear operations, and provides optional edge interrupt handling.

## Important APIs/Data Structures
`struct mlxbf3_gpio_context` embeds `struct gpio_generic_chip` and stores four MMIO bases: `gpio_set_io`, `gpio_clr_io`, `gpio_io`, and `gpio_cause_io`. The immutable `gpio_mlxbf3_irqchip` supplies edge IRQ type, enable, disable, and a no-op ack for `handle_edge_irq`.

## Control Flow
`mlxbf3_gpio_probe()` maps four platform resources, initializes a generic GPIO chip with separate set/clear data and direction registers, sets request/free and pin-range callbacks, optionally wires a gpiolib irqchip and requests a shared parent IRQ, then registers the chip. IRQ enable clears pending cause and sets event enable; disable clears event enable and pending cause. The parent handler reads cause/event status, clears it, and calls `generic_handle_domain_irq()` per set bit. Shutdown disables and clears all interrupts.

## Dependencies
The driver depends on ACPI ID `MLNXBF33`, the BlueField-3 pinctrl device named `MLNXBF34:00`, gpiolib generic MMIO, platform IRQs, and a soft dependency on `pinctrl-mlxbf3`.

## Integration Points
`mlxbf3_gpio_add_pin_ranges()` maps either a 32-pin block or a 24-pin block to the BlueField-3 pinctrl device. Optional IRQ support uses direct shared parent IRQ request rather than gpiolib's parent handler. `gpiochip_generic_request/free` integrate pinctrl ownership with gpiolib requests.

## Risks
IRQ type changes only OR enable bits into rise/fall registers and do not clear old trigger bits, so changing from both-edge to single-edge may retain stale configuration. `switch(chip->ngpio)` is style-only but lacks a space. Resource order is critical because all four MMIO windows have overlapping offsets with different meanings. The no-op ack relies on the parent handler clearing cause bits.

## Test/Build Signals
Build with ACPI, GPIO_GENERIC, and pinctrl support. Runtime validation includes registration of 32- and 24-line blocks, successful pin-range addition to `MLNXBF34:00`, set/clear direction behavior, interrupt delivery for rising/falling/both edge, and shutdown clearing all cause/event bits.
