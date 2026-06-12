# Research: sources/linux/drivers/tty/serial/8250/8250_aspeed_vuart.c

## Purpose
Implements the BMC-side driver for Aspeed virtual UART hardware, exposing the VUART through the generic 8250 core while configuring host LPC address, SIRQ, polarity, enablement, and host TX discard policy.

## Important APIs/Data Structures
`struct aspeed_vuart` stores device, 8250 line, throttle timer, and registered port pointer. Sysfs attributes `lpc_address`, `sirq`, and `sirq_polarity` control host-facing configuration. Custom 8250 hooks include startup/shutdown, throttle/unthrottle, and `aspeed_vuart_handle_irq()`.

## Control Flow
Probe creates sysfs files, reads port properties and clock, configures the 8250 template, registers the port, applies DT/default LPC/SIRQ settings, enables the VUART, and initially discards host TX until the tty is opened. The IRQ handler checks flip-buffer space before draining RX; if full, it masks RX interrupts and schedules a timer to retry unthrottling.

## Dependencies
Depends on platform/OF matching, clocks, syscon/regmap for optional strap-based polarity sensing, tty flip-buffer space reporting, and generic 8250 registration.

## Integration Points
Matches `aspeed,ast2400-vuart` and `aspeed,ast2500-vuart`. Integrates with 8250 via `serial8250_register_8250_port()` and `serial8250_get_port()`, and exposes board policy knobs through sysfs.

## Risks
Error paths after port registration jump only to sysfs removal and do not unregister the 8250 port, so invalid later DT properties could leak a registered line. Flow-control behavior is timing-sensitive because the hardware can overrun tty buffers before normal ldisc throttling.

## Test/Build Signals
Runtime signals include sysfs attribute reads/writes, DT property parsing, host console traffic without flip-buffer overruns, timer-based unthrottle, open/close host TX discard changes, and remove disabling the VUART and unregistering the port.
