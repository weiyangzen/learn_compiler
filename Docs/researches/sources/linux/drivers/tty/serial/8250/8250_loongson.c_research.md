# Research: sources/linux/drivers/tty/serial/8250/8250_loongson.c

## Purpose

`8250_loongson.c` is an OF platform driver for Loongson UARTs using the 8250 core. It handles SoC-specific modem signal inversion and optional fractional divisor support while managing clocks, resets, and suspend/resume.

## Important APIs and Data Structures

`struct loongson_uart_ddata` describes whether the hardware has a fractional divisor register and which MCR/MSR bits must be inverted. Two static data entries cover `ls2k0500` and `ls2k1500`.

`struct loongson_uart_priv` stores the registered line, optional clock, MMIO resource, reset control, and device data.

Custom accessors are `loongson_serial_in()`, `loongson_serial_out()`, and `serial_fixup()`. Fractional baud support is provided by `loongson_frac_get_divisor()` and `loongson_frac_set_divisor()`.

## Control Flow

Probe allocates private state, obtains match data, fills `uart_8250_port`, maps the MMIO resource, installs serial accessors, optionally installs fractional divisor hooks, reads generic port properties, obtains a clock if firmware did not provide `uartclk`, deasserts reset, registers the 8250 port, and stores the line.

Remove unregisters the line and reasserts reset. Suspend calls `serial8250_suspend_port()` and disables the clock unless the port is an active console with console suspend disabled. Resume reenables the clock in the same condition and resumes the line.

## Dependencies

The driver depends on the OF platform bus, common 8250 core, reset controller framework, optional clock framework, device properties, and Loongson-compatible strings.

## Integration Points

The driver registers as `loongson-uart` and matches `loongson,ls2k0500-uart` and `loongson,ls2k1500-uart`. It integrates with the 8250 core through custom serial accessors and divisor hooks.

## Risks

`loongson_serial_out()` calls `serial_fixup(p, offset, value)` after shifting `offset`, while `serial_fixup()` switches on unshifted register constants. With `regshift` set to zero in this driver, the shifted and unshifted values are currently the same; changing regshift would break MCR inversion.

Suspend/resume calls clock prepare/disable even when `priv->clk` is only populated if firmware did not supply `uartclk`. If a port uses a firmware clock-frequency and no clock handle, PM clock handling depends on `clk_disable_unprepare(NULL)` being benign in this environment.

## Test and Build Signals

Build signals include the OF match table and PM ops. Runtime validation includes correct RTS/DTR and CTS/DSR polarity for each compatible, fractional baud accuracy on `ls2k1500`, reset assertion/deassertion, and suspend/resume with console and non-console ports.
