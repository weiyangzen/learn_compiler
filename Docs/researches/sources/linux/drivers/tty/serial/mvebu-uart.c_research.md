# Research: sources/linux/drivers/tty/serial/mvebu-uart.c

## Purpose
This file implements the Marvell Armada 3700 UART serial driver and its companion UART clock provider. It supports two `ttyMV` ports, standard and extended register layouts, early and normal console output, optional separate RX/TX interrupts, suspend/resume state save, and a clock driver that manages shared UART clock-selection registers.

## Important APIs and Data Structures
- `struct mvebu_uart_driver_data` describes standard versus extended UART register offsets and RX/TX ready bits.
- `struct mvebu_uart` stores the `uart_port`, clock, IRQs, matched layout data, and optional PM register snapshot.
- `mvebu_uart_ports[MVEBU_NR_UARTS]` is the static two-port array.
- `mvebu_uart_ops` provides serial-core callbacks.
- `struct mvebu_uart_clock_base` and `struct mvebu_uart_clock` implement the two-output clock provider.
- `mvebu_uart_lock` protects shared `UART_BRDV` access because UART1's BRDV register also controls parent clock and dividers for both UARTs.

## Control Flow
Driver init registers the UART driver, the UART clock platform driver, and then the UART platform driver. UART probe chooses a line from the `serial` alias or a fallback counter, initializes a static port, maps MMIO, allocates per-port private data, gets the optional fixed clock, records one summed IRQ or named `uart-rx`/`uart-tx` IRQs, performs a soft reset, and adds the port.

Startup resets FIFOs, clears sticky error bits, enables break/error and RX-ready interrupts, and requests either the summed IRQ handler or separate RX/TX handlers. RX reads status and characters until no RX or break state remains, accounts parity/frame/overrun/break, clears extended-UART sticky error bits, applies status masks, handles sysrq, and pushes TTY buffers. TX uses `uart_port_tx_limited()` until FIFO full. Termios only supports a constrained 8-bit mode set; it computes legal baud bounds, programs BRDV/OSAMP through `mvebu_uart_baud_rate_set()`, and reports the actual baud.

The clock provider probes a separate compatible, maps UART1 and UART2 BRDV resources directly, chooses a usable parent clock, registers `uart_1` and `uart_2`, and on first prepare reprograms parent selection/dividers while recalculating current UART baud divisors to avoid changing console baud mid-boot.

## Dependencies
- Linux serial core, TTY flip buffers, console/earlycon, platform/OF, clocks and clk-provider APIs, MMIO polling, PM, and math helpers.
- UART compatibles: `marvell,armada-3700-uart` and `marvell,armada-3700-uart-ext`.
- Clock compatible: `marvell,armada-3700-uart-clock`.
- Console code depends on `CONFIG_SERIAL_MVEBU_CONSOLE`; poll methods on `CONFIG_CONSOLE_POLL`; PM save/restore on `CONFIG_PM`.

## Integration Points
- Normal devices appear as `ttyMV*` and use `PORT_MVEBU`.
- Early console declarations include plain `ar3700_uart` and OF earlycon for `marvell,armada-3700-uart`.
- DT may provide an old single summed IRQ binding or newer named RX/TX IRQs.
- The clock provider supplies named clocks `uart_1` and `uart_2` for UART consumers.

## Risks
- Shared BRDV bits and swapped documented clock-disable bits make register locking and bit selection error-prone.
- Extended UART requires explicit sticky error clearing; missing that path can lead to interrupt loops.
- The driver has an init path but no explicit platform-driver exit, matching built-in style through `arch_initcall`.
- The UART clock driver maps resources with `devm_ioremap()` intentionally to avoid conflicts, so resource ownership relies on documented sharing.
- Termios support is intentionally limited; unsupported termios bits are preserved from old settings or forced to CS8.

## Test and Build Signals
- Build coverage requires Armada 3700 UART support and the clock provider path in the same file.
- Runtime success signals include successful registration of `ttyMV*`, usable `uart_1`/`uart_2` clocks, `Using parent clock ... as base UART clock`, working early console, and correct operation with both summed and split IRQ bindings.
- Failure signals include more than two UART aliases, missing mandatory clock for extended UART, missing named IRQs in new bindings, no usable parent clock for the clock provider, or failed `uart_add_one_port`.
