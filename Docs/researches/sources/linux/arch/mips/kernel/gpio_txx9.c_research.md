# Research: sources/linux/arch/mips/kernel/gpio_txx9.c

## Purpose
This file implements a simple `gpio_chip` driver for TXx9 SoC GPIO hardware. It maps the TXx9 PIO register block and exposes GPIO get/set and direction changes to the generic GPIO subsystem.

## Important APIs/Data Structures
- `static struct gpio_chip txx9_gpio_chip` publishes `.get`, `.set`, `.direction_input`, and `.direction_output`.
- `txx9_pioptr` is the mapped `struct txx9_pio_reg __iomem *` used for register access.
- `txx9_gpio_lock` serializes read-modify-write sequences across `dout` and `dir`.

## Control Flow
- `txx9_gpio_init()` maps the hardware, fills `base` and `ngpio`, then registers the chip with `gpiochip_add_data()`.
- Reads use `txx9_gpio_get()` against `din`.
- Output updates route through `txx9_gpio_set_raw()`, then the public set and direction helpers wrap that with locking and `mmiowb()`.
- Direction changes rewrite bits in the `dir` register to switch between input and output mode.

## Dependencies
- Uses the generic GPIO framework in `<linux/gpio/driver.h>`.
- Performs MMIO via `<linux/io.h>` and relies on the TXx9 register layout from `<asm/txx9pio.h>`.

## Integration Points
- Called by TXx9 platform initialization code that knows the hardware base address and GPIO numbering.
- Integrates directly with the kernel GPIO core, so consumers will see a normal `gpio_chip`.

## Risks
- All state changes are raw MMIO bit twiddles; an incorrect base address or bit index would manipulate the wrong hardware pins.
- There is no per-pin capability validation here, so caller-provided `base`/`num` must match the actual SoC block.

## Test/Build Signals
- Main build signal is successful registration of the chip and no `ioremap` failure in `txx9_gpio_init()`.
- Runtime verification is straightforward GPIO read/write and direction toggling on TXx9 boards.
