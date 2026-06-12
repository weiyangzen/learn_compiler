# Research: sources/linux/drivers/tty/serial/sc16is7xx.c

## Purpose
`sc16is7xx.c` is the common UART core for NXP SC16IS7xx SPI/I2C UART expanders. It registers the `ttySC` UART driver, owns common chip setup/removal, handles RX/TX/modem interrupts or polling, configures baud/termios/RS485/IrDA/GPIO support, and exports the common probe/remove/regmap/devtype helpers consumed by the I2C and SPI transport files.

## Important APIs/Data Structures
- `struct sc16is7xx_devtype` instances describe chip variants by name, GPIO count, and UART count.
- `struct sc16is7xx_one` wraps one `uart_port`, one regmap, per-port mutex, deferred TX/register/modem-status work, cached modem state, and FIFO buffer.
- `struct sc16is7xx_port` is the device-wide container: clock, optional gpiochip, modem-control mask, kthread worker, optional polling work, and flexible array of ports.
- Exported APIs are `sc16is7xx_probe()`, `sc16is7xx_remove()`, `sc16is7xx_regcfg`, `sc16is7xx_dt_ids`, devtype constants, `sc16is7xx_regmap_name()`, and `sc16is7xx_regmap_port_mask()`.
- `sc16is7xx_ops` provides UART callbacks for startup/shutdown, termios, TX/RX control, modem control, break, PM, verify/config, and RS485 configuration through `port->rs485_config`.

## Control Flow
- Module init registers `sc16is7xx_uart`; bus-specific modules call `sc16is7xx_probe()` with per-port regmaps and IRQ.
- Probe validates regmap access, resolves clock frequency from clk/property/platform data, starts a FIFO-scheduled kthread worker, resets the chip, initializes each channel, optionally configures IrDA/modem GPIO mode/gpiochip, then requests IRQ or enables polling fallback.
- Channel setup allocates a global tty line ID, initializes `uart_port`, reads RS485 firmware mode, disables interrupts and TX/RX, registers the port with `uart_add_one_port()`, enables enhanced features, and powers the channel down.
- Runtime RX/TX runs from threaded IRQ/poll/kthread work. `sc16is7xx_irq()` loops over ports until no pending IIR source remains. RX drains FIFO into tty flip buffers; TX drains the core xmit kfifo to THR, updates `uart_xmit_advance()`, and toggles THRI interrupts.
- Register updates for IER, modem control, and RS485 are queued into `reg_work` so port-lock callers do not perform sleeping regmap I/O directly.
- Removal unregisters GPIO and UART ports, frees line IDs, cancels delayed work, stops the worker, powers ports down, and disables the clock.

## Dependencies
- Linux serial core (`uart_driver`, `uart_port`, tty flip buffer, RS485 helpers), regmap, clk, kthread worker, IDA, GPIO consumer/driver, device properties, IRQ, and module infrastructure.
- Depends on `sc16is7xx.h` for exported common interfaces used by bus transports.
- Uses `serial_core.c` services via `uart_register_driver()`, `uart_add_one_port()`, `uart_remove_one_port()`, `uart_get_baud_rate()`, `uart_update_timeout()`, `uart_handle_*_change()`, and `uart_insert_char()`.

## Integration Points
- I2C/SPI wrappers provide regmaps with per-port address masks and call common probe/remove.
- Firmware properties include `clock-frequency`, `irda-mode-ports`, `nxp,modem-control-line-ports`, `reset-gpios`, and RS485 properties consumed by serial core.
- Optional gpiochip exposes non-modem chip GPIOs, while selected GPIO banks may be reserved for modem-control pins.
- Device tree compatible table is exported so both bus drivers share the same match data.

## Risks
- Register address aliasing is significant: enhanced and special register windows overlap normal registers. The per-port mutex and regcache bypass in `sc16is7xx_regs_lock()` are critical to avoid IRQ handlers reading the wrong register window.
- Deferred register writes must preserve ordering with port state; bugs in `config.flags/mask/val` merging can leave interrupts or modem lines inconsistent.
- Polling fallback repeats the IRQ handler every 10 ms and can hide IRQ wiring issues while increasing latency or CPU use.
- Cleanup paths mix line ID freeing, UART registration state, gpiochip removal, worker cancellation, and clock state; partial probe failures need careful unwinding.
- RS485 support rejects `delay_rts_after_send` although the supported template advertises it for validation compatibility.

## Test/Build Signals
- Build requires serial core, regmap, and either SPI/I2C wrapper modules importing namespace `SERIAL_NXP_SC16IS7XX`.
- Useful compile signals include `CONFIG_SERIAL_SC16IS7XX`, `CONFIG_GPIOLIB`, and RS485/gpio property coverage.
- Runtime smoke signals: `ttySC*` registration, successful regmap read of LSR during probe, IRQ or polling RX/TX, RS485 ioctl behavior, optional gpiochip registration, and suspend/power toggling through IER sleep bit.
