# Research: sources/linux/arch/arm64/include/asm/semihost.h

## Purpose
This header provides a tiny arm64 semihosting output helper used for early console or debugging environments.

## Important APIs/data structures
The single export is `smh_putc(struct uart_port *port, unsigned char c)`, which issues `hlt 0xf000` with semihosting call number 3 and the address of the byte to print.

## Control flow
There is no branching. The helper moves arguments into `x0`/`x1` and traps into the semihosting monitor.

## Dependencies
It forward-declares `struct uart_port` and depends on the semihosting environment honoring the conventional trap number and operation code.

## Integration points
Early console or debug UART code can call this helper to emit characters without a full device driver. It is intentionally architecture- and environment-specific.

## Risks
Semihosting is not generally available on production systems. Calling this helper in the wrong environment would trap unexpectedly. The unused `port` parameter also shows that the function exists to satisfy a generic callback shape rather than use hardware state.

## Test/build signals
Validation requires a semihosting-capable execution environment, typically emulators or debug monitors. There are no internal checks.
