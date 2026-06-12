# Research: sources/linux/drivers/tty/serial/serial_core.c

## Purpose
`serial_core.c` is the central Linux UART core implementation. It bridges low-level `uart_port` drivers to the tty layer, handles registration/removal, tty operations, open/close/hangup, TX buffering, modem control, termios, RS485/ISO7816 ioctls, power management, console helpers, sysrq, and the newer serial-base controller/port device model.

## Important APIs/Data Structures
- `uart_register_driver()`/`uart_unregister_driver()` allocate per-line `uart_state`, register tty drivers, and install tty operations.
- `serial_core_register_port()`/`serial_core_unregister_port()` create serial-base devices and call the internal add/remove port paths.
- Exported driver helpers include `uart_write_wakeup()`, `uart_update_timeout()`, `uart_get_baud_rate()`, `uart_get_divisor()`, `uart_console_write()`, `uart_parse_earlycon()`, `uart_parse_options()`, `uart_set_options()`, `uart_suspend_port()`, `uart_resume_port()`, `uart_match_port()`, `uart_handle_dcd_change()`, `uart_handle_cts_change()`, `uart_insert_char()`, `uart_try_toggle_sysrq()`, and `uart_get_rs485_mode()`.
- Internal state centers on `struct uart_state`, `struct tty_port`, and low-level `struct uart_port` callbacks.
- `uart_ops` is the tty operation table; `uart_port_ops` plugs carrier, DTR/RTS, activation, and shutdown into tty_port.

## Control Flow
- Low-level drivers first call `uart_register_driver()`, then add ports through `uart_add_one_port()` from `serial_port.c`, which reaches `serial_core_register_port()`.
- Port registration creates or reuses a serial-base controller, adds a serial-base port device, optionally updates preferred console, links tty devices, configures hardware, registers tty/serdev devices, and clears `UPF_DEAD`.
- TTY open activates the tty port, powers the UART on, allocates xmit buffer, calls low-level startup, applies termios, and asserts DTR/RTS when appropriate.
- Writes enqueue bytes in the tty-port xmit kfifo; `uart_start()` and runtime PM kick low-level `start_tx()`.
- Close/hangup/shutdown stop RX/TX, drop modem lines, call low-level shutdown, synchronize IRQ, free xmit buffer, and power down.
- Ioctl paths handle serial_struct, modem control, counters, break, autoconfig, RS485, and ISO7816 using user-copy validation and low-level callbacks.
- Suspend/resume coordinates tty state, console state, modem lines, low-level startup/shutdown, RS485 reconfiguration, wake IRQs, and PM state.

## Dependencies
- Uses tty core, tty flip buffers, console, procfs, device core, GPIO descriptors, PM runtime, security/capability checks, sysrq, IRQ, user copy, serial-base private helpers, and `linux/serial_core.h`.
- Low-level drivers depend on this file's exported symbols for registration and common UART behavior.

## Integration Points
- `serial_port.c` exposes the public `uart_add_one_port()`/`uart_remove_one_port()` names while this file owns real registration logic.
- `serial_base_bus.c` provides serial-base controller/port devices used as parents for tty/serdev devices and runtime PM.
- RS485 device properties and GPIOs (`rs485-term`, `rs485-rx-during-tx`) are parsed here and then passed to low-level `rs485_config`.
- Console setup and preferred console matching connect firmware/command-line console selection to port registration.

## Risks
- Lifetime is subtle: `uart_port_ref()`/refcount/remove_wait protect detached ports, and incorrect locking can race tty operations with port removal.
- Runtime PM start-TX logic depends on `port->port_dev` being valid and active at the right time.
- RS485 sanitization intentionally tolerates legacy unsupported flags but rejects newer unsupported flags; driver-supported masks must be correct.
- Port registration has multiple allocations and device registrations; failure unwinding must remove serial-base devices and avoid stale `UPF_DEAD`/`port_dev`.
- Suspend/resume paths differ for consoles, wakeup-capable tty devices, and initialized ports, creating many state combinations.

## Test/Build Signals
- Build core serial support and representative low-level drivers that consume exported symbols.
- Runtime signals include tty device registration, serdev parent linkage, open/write/read/close, modem ioctls, RS485 ioctls and DT properties, console handoff, suspend/resume, and clean remove while ports are open.
