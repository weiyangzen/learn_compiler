# Research: sources/linux/drivers/tty/serial/lantiq.c

## Purpose
This file implements a serial-core platform driver for Lantiq ASC and Intel LGM ASC UARTs. It programs ASC FIFOs, baud generation, termios framing, interrupt routing, console output, and early console output for up to two ports.

## Important APIs and Data Structures
`struct ltq_uart_port` wraps `struct uart_port` with frequency/core clocks, per-SoC IRQ fields, a spinlock, and `struct ltq_soc_data`. `struct ltq_soc_data` selects IRQ fetch/request/free methods for legacy Lantiq three-IRQ hardware or Intel one-IRQ hardware. The `lqasc_pops` `uart_ops`, `lqasc_reg` `uart_driver`, `ltq_asc_match`, and optional `lqasc_console` are the main registration surfaces.

## Control Flow
Probe maps resources indirectly through serial-core request/config paths, obtains IRQs via SoC-specific callbacks, assigns a devicetree alias or fallback line, gets clocks, stores the port in `lqasc_port[]`, and calls `uart_add_one_port()`. Startup enables clocks, ungates the ASC core, configures FIFO triggers, enables async mode and error detection, requests IRQs, and enables RX/error/TX interrupt bits. RX IRQs clear pending status, drain FIFO data into the tty flip buffer with parity/frame/overrun handling, and TX IRQs feed bytes while TX FIFO space exists. Termios recomputes word length, parity, stop bits, masks, and the baud divider, then enables RX.

## Dependencies
The driver depends on platform devices, devicetree aliases and compatibles, clock APIs including legacy Lantiq clock helpers, raw MMIO accessors, serial core, tty flip buffers, and optional console/earlycon support.

## Integration Points
Devicetree compatibles `lantiq,asc` and `intel,lgm-asc` select different IRQ models. Serial core calls `lqasc_pops`; console setup uses `ttyLTQ`; earlycon declarations provide boot-time output for both compatibles. The code also preserves legacy Lantiq fallback line numbering for old non-common-clock builds.

## Risks
The RX path calls `tty_flip_buffer_push()` inside the FIFO loop and again after reading, which is functionally safe but less efficient. Probe stores `lqasc_port[line]` before checking `uart_add_one_port()` result and remove does not clear it. `lqasc_remove()` retrieves platform data as `struct uart_port *` even probe stored `struct ltq_uart_port *`, so the type expectation is fragile. Hardware modem control and break control are stubs.

## Test and Build Signals
Build signals include `CONFIG_SERIAL_LANTIQ`, `CONFIG_SERIAL_LANTIQ_CONSOLE`, common clock versus legacy Lantiq clock configurations, and the two compatible strings. Runtime signals include IRQ request success for both three-IRQ and common-IRQ variants, ttyLTQ port registration, correct baud programming from `freqclk`, RX error counter updates, and early console output before full probe.
