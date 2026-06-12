# Research: sources/linux/arch/sh/kernel/cpu/sh4a/serial-sh7722.c

## Purpose
Adds SH7722-specific serial pin initialization logic for the SCI/SCIF platform layer, specifically for the port mapped at `0xffe00000`.

## Important APIs/Data Structures
- `PSCR` points at the port-function control register used to switch serial pins.
- `sh7722_sci_init_pins()` inspects `uart_port.mapbase`, rewrites the relevant `PSCR` bits, and conditionally enables RTS/CTS wiring depending on `CRTSCTS`.
- `sh7722_sci_port_ops` exports that callback through `struct plat_sci_port_ops`.

## Control Flow
When the SCI driver initializes a port and calls the platform `init_pins` hook, `sh7722_sci_init_pins()` checks whether the port is the special `0xffe00000` instance. If so, it clears the relevant mux bits, re-enables the flow-control pins only when `CRTSCTS` is requested, and writes the updated configuration back to `PSCR`.

## Dependencies
Depends on the SH serial platform interface from `<linux/serial_sci.h>` and standard UART definitions from `<linux/serial_core.h>`. Raw register access is performed directly with `__raw_readw()` / `__raw_writew()`.

## Integration Points
Integrates with the `plat_sci_port_ops` hook chain used by SH serial platform data. Board setup code for SH7722 ports can attach `sh7722_sci_port_ops` so pinmux and flow-control wiring follow the configured termios flags.

## Risks
The logic only recognizes one `mapbase`, so additional ports or alternate pinmux scenarios need separate handling elsewhere. Because it rewrites a shared port-control register, accidental bit overlap with other functions could disturb unrelated pins.

## Test/Build Signals
Build signal is successful linkage with the SH SCI driver. Runtime validation is correct TX/RX operation on the target port and correct RTS/CTS behavior when `CRTSCTS` is toggled.
