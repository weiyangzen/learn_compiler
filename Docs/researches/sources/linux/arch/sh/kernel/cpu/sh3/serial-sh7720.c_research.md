# Research: sources/linux/arch/sh/kernel/cpu/sh3/serial-sh7720.c

## Purpose
This file implements SH7720-specific SCI pin initialization, selecting different port-control-register fields depending on which serial channel is being configured.

## Important APIs/data structures
- `sh7720_sci_init_pins(struct uart_port *port, unsigned int cflag)`: callback used by the SCI driver.
- `sh7720_sci_port_ops`: exported `plat_sci_port_ops` wrapper.
- Uses `PACR`, `PBCR`, and `port->mapbase` to choose the right mux writes.

## Control flow
- The callback exits early unless `CRTSCTS` is requested.
- It switches on `port->mapbase` and sets different bits in `PACR` or `PBCR` for the supported SH7720 SCIF blocks.
- The SCI driver reaches this logic through the `sh7720_sci_port_ops` structure.

## Dependencies
- SCI platform operation types and UART configuration flags.
- SH7720 port-control register definitions.
- Setup code that associates this ops table with SH7720 serial devices.

## Integration points
- Used by `setup-sh7720.c` and reused for SH7721 through the makefile mapping.
- Provides the serial pinmux/hardware-flow-control bridge between generic SCI code and SH7720-specific registers.
- Channel differentiation is based on MMIO base address, tying it closely to setup-file resources.

## Risks
- Hard-coded `mapbase` comparisons are fragile if resource definitions change.
- Unsupported or unexpected port bases quietly fall through without configuration.
- As with the other serial helpers, issues may remain hidden until flow-control paths are exercised.

## Test/build signals
- Build signal is successful linkage with SH7720/SH7721 setup files.
- Runtime checks should cover both serial channels and hardware-flow-control modes.
- Missing CTS/RTS or clock-pin behavior is the most likely regression symptom.

