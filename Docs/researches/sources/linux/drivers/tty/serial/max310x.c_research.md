# Research: sources/linux/drivers/tty/serial/max310x.c

## Purpose
This file implements the regmap-based Maxim MAX3107, MAX3108, MAX3109, and MAX14830 serial driver over SPI or I2C. It supports one to four UART ports per chip, shared IRQ dispatch, baud/PLL setup, hardware and software flow control, RS-485 control, optional GPIO controller exposure, and PM.

## Important APIs and Data Structures
`struct max310x_devtype` describes each chip variant, number of ports, revision ID, power register, and I2C address range. `struct max310x_if_cfg` abstracts SPI versus I2C extended-register behavior. `struct max310x_port` owns chip-level regmap, clock, GPIO chip, and flexible array of `struct max310x_one`; each `max310x_one` has a `uart_port`, per-port regmap, TX/modem/RS-485 work items, and RX buffer. `max310x_ops`, `max310x_uart`, `max310x_spi_driver`, and `max310x_i2c_driver` are the main entry points.

## Control Flow
SPI and I2C probe build one regmap per UART port, then call the shared `max310x_probe()`. Shared probe gets the reference clock, validates frequency range, detects the chip revision, resets each port, waits for startup, configures MODE1, programs clock source/PLL, allocates serial lines from `max310x_lines`, initializes port state, registers each UART, powers it down, optionally registers GPIOs, and requests a threaded shared IRQ. The IRQ thread dispatches per-port IRQs, reading global IRQ for multiport chips, then handling CTS, RX FIFO levels, and TX-empty events. TX, loopback, and RS-485 changes are deferred through work items; RX can batch-read when only overrun status matters or read per-byte status when error reporting is enabled.

## Dependencies
The driver depends on regmap, SPI, I2C, clocks or fixed `clock-frequency`, serial core, tty flip buffers, GPIO library when enabled, RS-485 serial-core support, device properties, OF and bus ID matching, and PM helpers.

## Integration Points
SPI compatibles and IDs cover `maxim,max3107`, `maxim,max3108`, `maxim,max3109`, and `maxim,max14830`; I2C IDs mirror the same variants. Serial ports appear as `ttyMAX` using major 204/minor 209. GPIO consumers can use the optional gpiochip for four pins per UART. RS-485 users call serial-core `rs485_config`, which schedules hardware transceiver-control updates.

## Risks
The shared init error path unconditionally references the SPI unregister label when I2C is enabled; configurations with I2C but no SPI need build coverage. `max310x_set_mctrl()` ignores the `mctrl` argument and relies on `port->mctrl` state being updated by serial core before scheduled work runs. Batched RX deliberately trades per-character error precision for throughput when only overrun is tracked. Multiport I2C address derivation is hardware-specific and depends on the supplied base address matching the datasheet range.

## Test and Build Signals
Build signals include SPI-only, I2C-only, SPI+I2C, GPIOLIB, and PM configurations. Runtime signals include revision detection, stable reference clock or PLL lock, successful registration of all chip ports, shared IRQ dispatch on multiport chips, RX error accounting, flow-control and RS-485 behavior, gpiochip registration when enabled, and clean remove with all work items canceled.
