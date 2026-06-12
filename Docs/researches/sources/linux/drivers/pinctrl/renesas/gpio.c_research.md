# Research: sources/linux/drivers/pinctrl/renesas/gpio.c

## Purpose

This file implements optional gpiolib support for the Renesas/SuperH PFC common driver. It exposes real GPIO pins backed by PFC data registers and, when legacy function-GPIO support is enabled, exposes a deprecated GPIO-style interface for requesting pin functions.

## Important APIs and Data Structures

- `struct sh_pfc_gpio_data_reg` stores a `pinmux_data_reg` pointer and a shadow value used for read-modify-write GPIO output operations.
- `struct sh_pfc_gpio_pin` maps a PFC pin index to a data-register index and bit.
- `struct sh_pfc_chip` wraps `struct gpio_chip`, the owning `struct sh_pfc`, mapped memory window, data-register shadow table, and per-pin data-register map.
- `gpio_pin_request()`, `gpio_pin_free()`, `gpio_pin_direction_input()`, `gpio_pin_direction_output()`, `gpio_pin_get()`, `gpio_pin_set()`, and `gpio_pin_to_irq()` are real GPIO callbacks.
- `gpio_function_request()` and `gpio_function_setup()` implement the optional legacy function-GPIO chip under `CONFIG_PINCTRL_SH_FUNC_GPIO`.
- `sh_pfc_register_gpiochip()` is the exported entry point called by `core.c`.

## Control Flow

`sh_pfc_register_gpiochip()` exits early when the SoC has no `data_regs` or when the platform resources do not cover the GPIO data-register address range. It validates IRQ resource count against `gpio_irq_size`, registers the real GPIO chip, and stores it on `pfc->gpio`.

Real GPIO setup allocates per-pin state, initializes `chip->regs` from current hardware data-register values, and maps each pin enum ID to a data register and bit. GPIO output writes update the shadow bit and write the whole data register. GPIO input reads the hardware data register and extracts the bit. Direction and request/free operations delegate to the pinctrl GPIO helpers.

On non-DT legacy systems with `CONFIG_PINCTRL_SH_FUNC_GPIO`, the file also registers pin ranges for GPIO-capable pins and creates a second GPIO chip whose request callback programs a function mark through `sh_pfc_config_mux()`.

## Dependencies

The file depends on gpiolib, pinctrl consumer helpers, spinlocks through the shared `struct sh_pfc`, and private helpers from `core.h`. It requires `pfc->info->data_regs`, `pfc->info->pins`, optional `gpio_irq` mappings, computed ranges from `sh_pfc_init_ranges()`, and ioremapped resource windows from `sh_pfc_map_resources()`.

Legacy function GPIO support depends on `CONFIG_PINCTRL_SH_FUNC_GPIO` and `pfc->info->func_gpios`.

## Integration Points

`core.c` calls `sh_pfc_register_gpiochip()` after pinctrl registration. The registered `gpio_chip` integrates with gpiolib and pinctrl through callbacks like `pinctrl_gpio_request()` and `pinctrl_gpio_direction_output()`.

IRQ integration is a simple lookup: `gpio_pin_to_irq()` searches SoC-provided GPIO-to-IRQ groups and returns the platform IRQ at the same group index. Legacy pin-range integration uses `gpiochip_add_pin_range()` for non-DT systems.

## Risks

`gpio_setup_data_reg()` calls `BUG()` if a pin enum ID cannot be found in any data register, so incomplete SoC data can crash during GPIO setup. Data-register writes use a software shadow initialized once at registration; concurrent hardware modification outside this driver can be overwritten by later GPIO writes.

The GPIO bit position is calculated as `reg_width - (bit + 1)`, so data-register enum ordering must match the hardware's most-significant-bit-first convention. `gpio_pin_to_irq()` returns `0` when no mapping is found, which may be ambiguous with a valid IRQ number on some systems.

## Test and Build Signals

Build signals include successful compilation when `CONFIG_PINCTRL_SH_PFC_GPIO` is enabled and no unresolved references to core helpers. Runtime probe should log the GPIO range handled by the chip.

Functional tests should request GPIOs, switch direction, set and read values, verify pinctrl handoff, and test GPIO-to-IRQ mappings for SoCs that define them. Legacy non-DT builds should also verify function-GPIO requests and the deprecation notice path.
