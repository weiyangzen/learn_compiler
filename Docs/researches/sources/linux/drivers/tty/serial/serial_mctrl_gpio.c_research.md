# Research: sources/linux/drivers/tty/serial/serial_mctrl_gpio.c

## Purpose
`serial_mctrl_gpio.c` provides shared helpers for UART drivers that implement modem-control lines with GPIO descriptors. It maps CTS/DSR/DCD/RI inputs and RTS/DTR outputs to `TIOCM_*` bits, supports IRQ-driven modem-status changes, and exports helpers for wake IRQ management.

## Important APIs/Data Structures
- `struct mctrl_gpios` stores the owning `uart_port`, GPIO descriptors, IRQ numbers, previous modem state, and enabled flag.
- `mctrl_gpios_desc[]` maps line names, `TIOCM_*` bits, and default GPIO directions.
- Exported APIs include `mctrl_gpio_set()`, `mctrl_gpio_get()`, `mctrl_gpio_get_outputs()`, `mctrl_gpio_to_gpiod()`, `mctrl_gpio_init_noauto()`, `mctrl_gpio_init()`, modem-status enable/disable helpers, and IRQ wake helpers.
- `mctrl_gpio_irq_handle()` updates serial counters and calls `uart_handle_dcd_change()`/`uart_handle_cts_change()` on GPIO input edges.

## Control Flow
- `mctrl_gpio_init_noauto()` allocates the descriptor object and requests any present `<name>-gpios` properties for a given index.
- `mctrl_gpio_init()` also stores the UART port, converts input GPIOs to IRQs, marks them `IRQ_NOAUTOEN`, and requests both-edge IRQ handlers.
- Drivers call `mctrl_gpio_set()` to drive RTS/DTR outputs from an mctrl bitmask and `mctrl_gpio_get()` to sample input modem lines.
- `mctrl_gpio_enable_ms()` records initial state and enables input IRQs; disable helpers turn them off synchronously or asynchronously.
- IRQ handlers diff current state against previous state, update `icount`, notify DCD/CTS changes, and wake `delta_msr_wait`.

## Dependencies
- Depends on GPIO consumer API, IRQ APIs, serial core, termios modem bits, device properties, devm allocation/request helpers, and module exports.
- Requires `serial_mctrl_gpio.h` for public declarations.

## Integration Points
- Low-level UART drivers can call these helpers instead of hand-rolling GPIO modem-control handling.
- Uses serial core modem-change callbacks so tty open/hangup and flow-control behavior remain centralized.
- Firmware property names are `cts-gpios`, `dsr-gpios`, `dcd-gpios`, `rng-gpios`, `rts-gpios`, and `dtr-gpios`.

## Risks
- IRQ indexes use zero as "not present"; if a valid IRQ number could be zero on a platform, enable/disable loops would skip it.
- Input line IRQs are requested for both edges; noisy GPIOs can cause high interrupt rates.
- `mctrl_gpio_set()` builds a descriptor array and bitmap; output ordering must stay aligned with `mctrl_gpios_desc`.
- Drivers must not also handle the same GPIO input changes separately after using `mctrl_gpio_init()`.

## Test/Build Signals
- Build with `CONFIG_GPIOLIB`; exports are compiled out to header stubs otherwise.
- Runtime signals include successful GPIO descriptor acquisition, IRQ conversion/request, DCD/CTS flow-control reactions, counter updates, and wake IRQ enable/disable during suspend paths.
