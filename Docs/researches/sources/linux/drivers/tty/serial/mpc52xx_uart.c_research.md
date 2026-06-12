# Research: sources/linux/drivers/tty/serial/mpc52xx_uart.c

## Purpose
This file implements the Linux serial-core UART driver for Freescale/NXP MPC52xx and MPC512x PSC blocks used in UART mode. It registers `ttyPSC` ports, supports optional console output, enumerates device-tree PSC nodes, and hides chip-family FIFO and register-layout differences behind a common `psc_ops` dispatch table.

## Important APIs and Data Structures
- `struct psc_ops` is the central abstraction for PSC variants. It supplies FIFO setup, readiness checks, IRQ handling, baud programming, clock hooks, register access, modem status, and console-safe interrupt masking.
- `mpc52xx_uart_ports[MPC52xx_PSC_MAXNUM]` stores the static `struct uart_port` array exported to serial core.
- `mpc52xx_uart_nodes[MPC52xx_PSC_MAXNUM]` records the device-tree node to line-number assignment used by both console setup and platform probe.
- Variant implementations include `mpc52xx_psc_ops`, `mpc5200b_psc_ops`, `mpc512x_psc_ops`, and `mpc5125_psc_ops`.
- `mpc52xx_uart_ops` provides serial-core callbacks such as `.startup`, `.shutdown`, `.set_termios`, `.start_tx`, `.stop_rx`, `.enable_ms`, and `.verify_port`.
- `mpc52xx_uart_driver` registers `ttyPSC` with major `204`, minor base `148`, and optional `mpc52xx_console`.

## Control Flow
Module initialization registers the UART driver, enumerates matching OF nodes, initializes the MPC512x shared FIFO controller if needed, and then registers the platform driver. Probe finds the pre-enumerated node index, fills the corresponding static `uart_port`, maps resource metadata, obtains IRQ information through `psc_ops->get_irq`, and calls `uart_add_one_port`.

Open/startup enables clocks when the variant provides a clock callback, requests the IRQ, resets RX/TX, initializes FIFOs, and enables TX/RX. Termios changes compute PSC mode registers from character size, parity, stop bits, and hardware flow control, flush TX with a bounded wait, reset both directions, program mode and baud through variant callbacks, update timeouts, and re-enable RX/TX. Interrupt handling locks the port, delegates variant filtering through `psc_ops->handle_irq`, and then loops through RX, TX, and modem-status work until no work remains or `ISR_PASS_LIMIT` is reached.

RX loops read while raw RX readiness is asserted, process sysrq/break/parity/frame/overrun state, clear error status, and push TTY flip buffers. TX uses `uart_port_tx()` and the variant `write_char` callback while hardware can accept bytes. Console writes mask PSC/FIFO interrupts, wait for TX-empty, emit CR before LF, and restore interrupt masks.

## Dependencies
- Linux serial core, TTY flip buffers, console, sysrq, platform device, OF address/IRQ helpers, and clocks.
- PowerPC MPC52xx/MPC512x register definitions from `asm/mpc52xx.h` and `asm/mpc52xx_psc.h`.
- Build-time feature gates: `CONFIG_PPC_MPC52xx`, `CONFIG_PPC_MPC512x`, `CONFIG_SERIAL_MPC52xx_CONSOLE`, and `CONFIG_PM`.

## Integration Points
- Device tree compatibles select the correct `psc_ops`: `fsl,mpc5200b-psc-uart`, `fsl,mpc5200-psc-uart`, legacy `mpc5200-psc-uart`, `mpc5200-serial`, `fsl,mpc5121-psc-uart`, and `fsl,mpc5125-psc-uart`.
- For MPC512x, the driver also locates `fsl,mpc5121-psc-fifo`, maps its FIFO controller, and uses a shared FIFOC IRQ.
- Serial core sees the device as `PORT_MPC52xx` and exposes ports as `ttyPSC*`.
- Console setup can run before platform probe, so it performs minimal OF resource lookup and ioremap itself.

## Risks
- `psc_ops` is a global pointer, so mixed variants in one system would be fragile; enumeration and probe assume a single active variant policy.
- The source comments call out a possible PSC FIFO status race where status bits may lag CPU FIFO accesses.
- Termios reset can drop pending RX/TX if the bounded flush expires.
- MPC512x FIFOC setup is global and must succeed before shared-IRQ ports function.
- Console setup ioremaps resources early and relies on later port setup to coexist with that mapping.

## Test and Build Signals
- Expected build coverage comes from kernel configurations enabling the relevant PowerPC SoC option and this serial driver, with optional console support.
- Runtime success signals include `Serial: MPC52xx PSC UART driver`, successful OF platform bind, `ttyPSC*` registration, working RX/TX interrupts, and console output when configured.
- Important negative signals are failed bus-frequency lookup, failed IRQ mapping, failed FIFOC map/clock/IRQ acquisition, failed memory-region request, or failed `uart_add_one_port`.
