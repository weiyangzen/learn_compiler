# Research: sources/linux/arch/sh/kernel/cpu/sh3/serial-sh770x.c

## Purpose
This file provides serial pin-initialization callbacks for SH770x-family SCI ports, handling SCK direction and the serial-function-register enable needed by the shared platform-device setup.

## Important APIs/data structures
- `sh770x_sci_init_pins(struct uart_port *port, unsigned int cflag)`: per-port pin setup callback.
- `sh770x_sci_port_ops`: `plat_sci_port_ops` structure exporting `.init_pins`.
- Register usage includes `SCPCR` and `SCPDR`, along with `port->mapbase` to special-case channel 2.

## Control flow
- The callback checks `cflag & CRTSCTS` and only enables clock-output wiring when hardware flow control is requested.
- It programs `SCPCR` differently for the port at `0xa4000150` versus the other SH770x serial mappings.
- It then sets the corresponding data bit in `SCPDR` to drive the SCK pin high.

## Dependencies
- SH serial core types from the SCI framework and UART headers.
- SH770x system-control registers `SCPCR` and `SCPDR`.
- Platform setup files that attach `sh770x_sci_port_ops` to `plat_sci_port` instances.

## Integration points
- Used by `setup-sh7705.c` and `setup-sh770x.c` to customize serial port bring-up.
- Invoked by the SCI driver during port initialization, not during platform registration.
- Serial hardware flow-control behavior depends on this callback for proper pin mux/direction.

## Risks
- The hard-coded `mapbase` special case is brittle and obscures why one port differs.
- Incorrect control-register writes can break SCK or hardware flow control without affecting basic probing.
- Because the callback is conditional on `CRTSCTS`, issues may only surface in specific serial configurations.

## Test/build signals
- Build signal is successful linkage of `sh770x_sci_port_ops` into the setup files.
- Runtime validation requires serial ports operating correctly with hardware flow control enabled.
- Failures would likely appear as broken modem-control or sync-clock behavior rather than missing ports.

