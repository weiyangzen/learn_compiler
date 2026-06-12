# Research: sources/linux/drivers/tty/serial/atmel_serial.c

## Purpose

`atmel_serial.c` is the Atmel/Microchip USART/UART serial driver. It supports classic PIO, PDC, and DMA transfer modes; RS485; ISO7816 smart-card mode; FIFO-aware hardware flow control; console/early-console operation; wakeup and suspend/resume; and exposes up to eight `ttyAT*` or `ttyS*` ports through serial core depending on configuration.

## Important APIs/data structures

- `struct atmel_uart_port` wraps `uart_port` with clocks, DMA/PDC buffers and channels, tasklets, RX ring, modem GPIOs, FIFO thresholds, cached suspend registers, ISO7816 limits, half-duplex state, and function pointers for selected RX/TX backends.
- `struct atmel_dma_buffer` describes PDC/DMA memory buffers; `struct atmel_uart_char` stores a received character with status in the software RX ring.
- `atmel_ports[ATMEL_MAX_UART]` is the static port array, and `atmel_ports_in_use` tracks allocated lines.
- `atmel_pops` is the serial-core `uart_ops` table, including PM, flush, line discipline, optional poll I/O, RS485, and ISO7816 integration.
- `atmel_uart` is the serial-core `uart_driver`; `ATMEL_DEVICENAME`, major, and minor depend on whether console support is built for the Atmel driver.
- Backend function pointers (`prepare_rx`, `schedule_rx`, `release_rx`, `prepare_tx`, `schedule_tx`, `release_tx`) select DMA, PDC, or PIO logic at runtime.

## Control flow

Driver init registers `atmel_uart` and then the platform driver. Probe runs under the `at91-usart` MFD parent, copies the parent OF node, chooses a line from `serial` alias or a free bit, probes FIFO size and RTS thresholds from DT, gets and enables the USART clock, optionally gets `gclk`, initializes the `uart_port`, initializes GPIO modem control, allocates the RX ring when not using PDC RX, adds the serial port, enables wakeup, sets initial RS485 RTS state when needed, detects IP type/version, and disables the peripheral clock until open.

Startup disables all interrupts, requests the shared/conditional-suspend IRQ, initializes tasklets, reloads DMA/PDC properties, selects backend operations, prepares RX/TX resources, enables FIFO and thresholds when available, resets receiver/status, enables TX/RX, starts the receive timeout timer or hardware timeout for DMA/PDC modes, and enables receive interrupts for PIO mode. Shutdown disables modem interrupts and all device interrupts, blocks tasklet scheduling, deletes timers, synchronizes IRQs, kills tasklets, stops RX/TX, resets status, releases DMA/PDC resources, resets the ring buffer, frees the IRQ, and flushes pending TX accounting.

The interrupt path reads pending status, defers work if the port is suspended, otherwise dispatches receive, status, and transmit handling. PIO receive stores status/data in the RX ring and pushes to TTY. DMA and PDC receive paths copy completed data from hardware buffers and use tasklets/timers to drain partial buffers. TX chooses `x_char`, FIFO/xmit data, DMA descriptors, or PDC buffers depending on backend and half-duplex state, with `tx_done_mask` adjusted for RS485 and ISO7816.

Termios rewrites mode bits for USART versus UART IP, calculates baud using fractional divisor when supported or optional `gclk` when it improves error, handles parity/stop/character size, updates read and ignore status masks, temporarily disables interrupts and TX/RX, programs BRGR/MR, resets status/RX, restores TX/RX, and enables or disables modem-status interrupts. RS485 config switches between RS485 and RS232 mode and adjusts TX completion interrupts. ISO7816 config validates protocol and FIDI/timeguard limits, backs up RS232 registers, programs smart-card clock and mode, and restores RS232 settings when disabled.

Console write saves and disables relevant interrupts, disables PDC TX while printing, ensures TX is enabled, writes in polled mode, waits for TX ready, restores PDC state, and restores interrupts. Early console supports Atmel USART compatibles through polled writes. Suspend/resume drains console TX, caches registers if console suspend is disabled, handles slow-clock wakeup constraints, replays pending interrupt work, restores cached registers/FIFO setup, and delegates to serial core.

## Dependencies

The file depends on serial core, TTY flip buffers, platform/MFD device topology, OF aliases/properties, clock and optional generic clock APIs, DMA engine and DMA mapping, Atmel PDC definitions, modem-control GPIO helpers, timers, tasklets, suspend helpers, console/sysrq/earlycon, user-access headers, and register definitions from `atmel_serial.h`.

## Integration points

It integrates with the `at91-usart` parent device, OF compatible IDs for Atmel USART/UART variants, serial core via `uart_add_one_port()`, RS485 via `uart_get_rs485_mode()` and `rs485_config`, ISO7816 via `iso7816_config`, DMA engine channels, PDC registers, GPIO modem control, console/earlycon, wakeup management, and PM callbacks. User-visible names are `ttyAT*` with Atmel console configuration or `ttyS*` otherwise.

## Risks

- The driver has three transfer backends plus FIFO and half-duplex modes; backend fallback must update operation pointers and resource ownership consistently.
- Suspend/resume can receive interrupts while suspended and replays pending work later, so `pending`, `pending_status`, and `lock_suspended` handling is sensitive.
- Clock selection between peripheral clock, divided clock, fractional baud, and `gclk` can produce subtle baud errors or leave `gclk` enabled on failure paths.
- RS485, ISO7816, and hardware handshaking all rewrite `ATMEL_US_MR`; mode transitions must preserve/restored RTS, BRGR, TTGR, and tx_done_mask correctly.
- PDC/DMA buffers and tasklets interact with IRQ teardown; missing synchronization can lead to use-after-free or lost RX data.
- Probe depends on parent resources and parent OF node rather than the child platform device alone.

## Test/build signals

Key build signals include `CONFIG_SERIAL_ATMEL`, `CONFIG_SERIAL_ATMEL_CONSOLE`, DMA engine support, Atmel PDC support, `CONFIG_ARCH_AT91`, OF, PM, and optional console polling. Runtime signals include successful MFD-child probe, `ttyAT*`/`ttyS*` creation, clock enable/disable balance, PIO/PDC/DMA RX and TX under load, FIFO threshold behavior, RS485 direction and delay behavior, ISO7816 enable/disable validation, console and early-console output, wakeup from serial activity, suspend/resume register restoration, and clean unbind with tasklets/buffers released.
