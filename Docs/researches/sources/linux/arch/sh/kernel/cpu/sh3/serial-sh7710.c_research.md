# Research: sources/linux/arch/sh/kernel/cpu/sh3/serial-sh7710.c

## Purpose
This file supplies the SH7710-specific SCI pin-initialization hook used by the platform serial devices.

## Important APIs/data structures
- `sh7710_sci_init_pins(struct uart_port *port, unsigned int cflag)`: callback that enables serial-function bits when hardware flow control is requested.
- `sh7710_sci_port_ops`: exported `plat_sci_port_ops` with `.init_pins` set.
- Uses the `PACR` system-control register to mux the relevant pins.

## Control flow
- The callback checks `CRTSCTS`; if hardware flow control is off, it leaves the pins alone.
- When flow control is requested, it ORs `0x8000` into `PACR` to enable the serial function.
- The SCI driver accesses this through `sh7710_sci_port_ops` during port setup.

## Dependencies
- SCI platform-operation types and UART termios flags.
- SH7710 system-control register definitions.
- Setup code that attaches this ops structure to the platform serial devices.

## Integration points
- Referenced by `setup-sh7710.c` and reused by SH7712 via the SH-3 backend selection.
- Provides the pinmux side of serial initialization for the SCI driver.
- Serial CTS/RTS operation depends on this callback when those modes are requested.

## Risks
- The implementation is minimal and assumes one PACR bit is sufficient for all relevant ports.
- As with the SH770x helper, regressions may only appear when `CRTSCTS` is used.
- Shared use across SH7710 and SH7712 means a change affects both subtypes.

## Test/build signals
- Build signal is successful linkage with SH7710/SH7712 setup files.
- Runtime validation should include hardware-flow-control testing on affected serial ports.
- A likely regression symptom is functional basic serial I/O but broken CTS/RTS operation.

