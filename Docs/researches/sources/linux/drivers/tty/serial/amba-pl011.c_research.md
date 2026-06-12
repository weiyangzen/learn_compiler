# Research: sources/linux/drivers/tty/serial/amba-pl011.c

## Purpose

`amba-pl011.c` is the full PL011/SBSA UART serial driver. It handles standard ARM PL011 AMBA devices plus vendor variants, SBSA UART platform devices, DMA-assisted transfers, RS485 timing, console and early-console operation, and PM integration while presenting `ttyAMA*` serial ports through serial core.

## Important APIs/data structures

- `enum { REG_* }` plus `pl011_std_offsets` and `pl011_st_offsets` abstract register offsets so standard, ST, NVIDIA, SBSA, and QDF2400 erratum variants can share code.
- `struct vendor_data` describes per-vendor behavior: register offsets, FIFO sizing, modem-bit definitions, access width, oversampling, DMA threshold support, CTS workaround, fixed-option behavior, and clock-rate programming.
- `struct uart_amba_port` wraps `uart_port` with clock, vendor data, interrupt mask, FIFO size, fixed baud, RS485 timers/state, and optional DMA state.
- `struct pl011_dmarx_data`, `struct pl011_dmatx_data`, and `struct pl011_dmabuf` manage DMA channels, buffers, cookies, polling timer, and queued TX state when `CONFIG_DMA_ENGINE` is enabled.
- `amba_pl011_pops` and `sbsa_uart_pops` are the serial-core operation tables. SBSA uses a reduced path with fixed 8n1/fixed baud and no modem control.
- `amba_reg` is the `ttyAMA` `uart_driver`; `amba_ports[UART_NR]` holds active lines.

## Control flow

AMBA probe selects a free port, obtains the clock, chooses vendor data from `pl011_ids`, initializes access width and FIFO size, sets RS485 support, initializes hrtimers, maps resources through `pl011_setup_port()`, and registers with serial core through `pl011_register_port()`. SBSA probe follows a parallel platform-driver path, requires `current-speed` from DT when present, uses `vendor_sbsa`, and registers the same `ttyAMA` driver.

Startup performs hardware initialization, enables the clock, clears pending receive/error interrupts, requests a shared IRQ, programs FIFO interrupt levels, enables UART/RX/TX depending on RS485 state, starts DMA, and enables interrupts. The main IRQ handler reads raw interrupt status masked by `uap->im`, applies the CTS workaround when needed, clears handled causes, dispatches RX via DMA or PIO, handles modem delta events, and drains TX.

PIO receive moves FIFO data into the TTY layer through `pl011_fifo_to_tty()` and tries to re-enter RX DMA after fallback. TX prioritizes `x_char`, then the xmit FIFO, and keeps TX interrupts enabled only while more data remains. DMA paths allocate buffers, submit cyclic-ish RX/TX transfers, fall back to PIO when submission fails, and flush/terminate during shutdown or buffer reset.

Termios computes baud using 8x or 16x clocking depending on vendor oversampling, optionally reprograms the UART clock, sets frame format, status masks, hardware flow control, ST oversampling workarounds, divisors, and LCRH registers. RS485 uses a small state machine (`OFF`, `WAIT_AFTER_RTS`, `SEND`, `WAIT_AFTER_SEND`) with hrtimers to honor RTS delays and TX drain time.

Console support registers an nbcon-capable `ttyAMA` console with atomic and threaded write callbacks. Early console handlers cover `"arm,pl011"`, `"arm,sbsa-uart"`, and QDF2400 erratum 44 paths.

## Dependencies

The driver depends on AMBA and platform bus APIs, serial core, TTY flip buffers, console/earlycon/nbcon, clocks, DMA engine, DMA mapping and scatterlist helpers, pinctrl PM state helpers, device property/OF/ACPI matching, hrtimers, timers, and ARM AMBA UART register definitions.

## Integration points

It integrates with AMBA matching through `pl011_ids`, platform matching for SBSA through OF/ACPI tables, serial core through `uart_add_one_port()`, RS485 configuration through `uart_get_rs485_mode()` and `rs485_config`, DMA engine channels when available, pinctrl sleep/default states, ACPI SPCR early console behavior, and system PM via `SIMPLE_DEV_PM_OPS`. User-visible ports are `ttyAMA*`.

## Risks

- Vendor register-offset abstraction is central; wrong `vendor_data` or access width can write the wrong registers.
- DMA/PIO fallback paths are lock-sensitive and must preserve interrupt masks, flip-buffer pushing, and DMA timer state.
- RS485 timers interact with TX interrupt/DMA completion and must not leave RX disabled or RTS in the wrong state.
- `pl011_set_termios()` changes clock rates for some variants; failure or unexpected parent-clock behavior can break baud programming.
- Console and early console paths bypass much of normal startup and must preserve firmware-initialized state, especially for SBSA.
- Global `amba_ports` assignment mixes DT aliases and non-aliased devices; the driver warns that enumeration may be unpredictable in mixed systems.

## Test/build signals

Important build signals include `CONFIG_SERIAL_AMBA_PL011`, `CONFIG_SERIAL_AMBA_PL011_CONSOLE`, `CONFIG_DMA_ENGINE`, `CONFIG_CONSOLE_POLL`, `CONFIG_ACPI_SPCR_TABLE`, OF, ACPI, and PM sleep. Runtime signals include `ttyAMA*` enumeration, AMBA and SBSA probe, console/earlycon output, DMA channel acquisition/fallback, correct baud/flow-control programming across vendor variants, RS485 direction timing, IRQ-driven RX/TX under load, suspend/resume recovery, and no interrupt storms after startup/shutdown.
