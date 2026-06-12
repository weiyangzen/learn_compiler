# Research: sources/linux/drivers/tty/serial/mps2-uart.c

## Purpose
This file implements a compact serial-core driver for the ARM MPS2 UART. It supports up to three `ttyMPS` ports, normal and early console output, simple RX/TX interrupt handling, and either a combined interrupt line or separate RX/TX/overrun interrupts.

## Important APIs and Data Structures
- `struct mps2_uart_port` embeds `struct uart_port` and stores the device clock, optional separate TX/RX IRQs, and flags.
- Register constants define the UART data, state, control, interrupt, and baud-divisor registers, plus grouped enable masks for TX and RX.
- `mps2_uart_pops` is the serial-core `uart_ops` table.
- `ports_idr` maps console indices to allocated ports and supports alias-based or cyclic line assignment.
- `mps2_uart_driver` registers `ttyMPS` with `MPS2_MAX_PORTS`.

## Control Flow
Probe allocates a port, obtains a line number from the `serial` OF alias or an IDR slot, detects whether only one IRQ is present, maps the MMIO resource, reads the input clock rate, records IRQs, and calls `uart_add_one_port`.

Startup disables RX/TX groups, requests either one combined IRQ or three separate IRQ handlers, and then enables RX and TX groups. Shutdown disables the groups and frees the requested IRQs. TX starts by enabling TX interrupts and immediately calls `mps2_uart_tx_chars()` to prime transmission; the TX handler clears the TX interrupt and continues draining the xmit FIFO through `uart_port_tx()`. RX handling loops while the RX-full state bit is set, reads bytes from `UARTn_DATA`, increments counters, inserts normal TTY chars, and pushes the flip buffer. Overrun handling reports RX overrun to TTY and acknowledges TX-overrun if observed.

Termios is intentionally narrow: it forces 8 data bits, no parity, one stop bit, and no CRTSCTS/CMSPAR, then programs `UARTn_BAUDDIV` from `port->uartclk / baud`.

## Dependencies
- Linux serial core, TTY flip buffers, console/earlycon, IDR, platform devices, OF, clocks, and MMIO helpers.
- The OF binding compatible is `arm,mps2-uart`.
- Console features are guarded by `CONFIG_SERIAL_MPS2_UART_CONSOLE`.

## Integration Points
- Registered through `arch_initcall(mps2_uart_init)`, which registers the UART driver and then the platform driver.
- Early console is declared with `OF_EARLYCON_DECLARE(mps2, "arm,mps2-uart", ...)`.
- The driver expects `platform_irq_count(pdev)` to distinguish the combined-IRQ binding from the multi-IRQ binding.
- Serial devices appear as `ttyMPS*` and use `PORT_MPS2UART`.

## Risks
- There is no remove path, so this is suited to non-hotpluggable platform devices.
- Termios ignores most requested framing and flow-control options by forcing 8N1 without hardware flow control.
- TX readiness treats "not TX full" as empty for `tx_empty`, matching a very small FIFO model but not a true shift-register-empty signal.
- The combined IRQ handler services only one class per entry because it returns after the first handled sub-handler.
- Probe allocates an IDR slot before full port initialization; failures after line assignment do not visibly remove the IDR entry.

## Test and Build Signals
- Build coverage requires the MPS2 UART serial option and, for console paths, `CONFIG_SERIAL_MPS2_UART_CONSOLE`.
- Runtime success signals are successful `ttyMPS*` registration, valid clock acquisition, correct IRQ request pattern for the board binding, and working early console with `arm,mps2-uart`.
- Failure signals include `failed to register combinedirq`, `failed to register rxirq`, `failed to register txirq`, failed MMIO mapping, failed clock lookup, or exhausted `MPS2_MAX_PORTS` IDR slots.
