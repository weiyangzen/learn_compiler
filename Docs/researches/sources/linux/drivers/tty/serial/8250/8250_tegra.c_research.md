# Research: sources/linux/drivers/tty/serial/8250/8250_tegra.c

## Purpose
This file registers NVIDIA Tegra UARTs as fixed-type 8250 ports. It handles Tegra clock and reset resources, installs a break-drain helper for Tegra-specific error handling, supports device tree and ACPI matching, and preserves console clocking across suspend/resume.

## Important APIs And Data Structures
- `struct tegra_uart` stores the optional clock, optional shared reset, and registered 8250 line number.
- `tegra_uart_handle_break()` drains RX while break/error bits remain set, with a bounded timeout.
- `tegra_uart_probe()` creates a `struct uart_8250_port` configured as `PORT_TEGRA`, MMIO32, `regshift = 2`, fixed type and fixed port.
- `tegra_uart_suspend()` and `tegra_uart_resume()` use `serial8250_get_port()` to inspect console status before gating the clock.
- Match tables cover OF `"nvidia,tegra20-uart"` and ACPI `"NVDA0100"`.

## Control Flow
Probe allocates private state, initializes a temporary 8250 port, maps the memory resource, reads generic UART port properties, gets an optional shared reset, obtains/enables a clock if firmware did not provide `uartclk`, deasserts reset, and registers the port. On failure after reset deassertion, it asserts reset and disables the clock. Remove unregisters the line, asserts reset, and disables the clock.

Suspend first suspends the 8250 port, then disables the clock unless the port is the active console and console suspend is disabled. Resume mirrors this by preparing/enabling the clock when needed, then resuming the 8250 port.

## Dependencies
- Generic 8250 registration, `serial8250_get_port()`, and suspend/resume helpers.
- Platform resources, `devm_ioremap()`, OF/ACPI matching, reset framework, and common clock framework.
- Console state helpers `uart_console()` and `console_suspend_enabled`.

## Integration Points
- Built by `CONFIG_SERIAL_8250_TEGRA` as `8250_tegra.o`.
- Device tree nodes with `"nvidia,tegra20-uart"` and ACPI devices with `"NVDA0100"` bind to this platform driver.
- The driver registers ttyS-style 8250 ports rather than the separate high-speed `serial-tegra` driver.
- The custom `handle_break` callback plugs into the common 8250 RX break path.

## Risks
- If `uartclk` is supplied by firmware, `uart->clk` can remain NULL; remove and suspend paths call clock helpers with that field and rely on helper tolerance for NULL clocks.
- The break handler consumes RX bytes while error bits persist. Incorrect LSR behavior could drop data or spin until timeout.
- Reset control is optional and shared; incorrect reset wiring can affect other consumers.
- Console clock retention depends on `uart_console()` state and `console_suspend_enabled`; suspend testing must cover console and non-console use.

## Test/Build Signals
- Build signal: requires `CONFIG_SERIAL_8250_TEGRA` with `SERIAL_8250` and Tegra or `COMPILE_TEST`.
- Runtime signal: probe should deassert reset, register one 8250 line, and expose a Tegra port type with 32-byte FIFO defaults from the common core.
- Runtime signal: suspend/resume should keep a console UART clocked when console suspend is disabled and gate it otherwise.
- Runtime signal: break-condition tests should show RX/error drain without repeated unhandled break interrupts.
