# Research: sources/linux/drivers/tty/serial/sb1250-duart.c

## Purpose
Implements the Broadcom/Sibyte BCM1250/BCM112x/BCM1480 on-chip DUART serial driver. It exposes up to four `duart` ports, supports interrupt-driven RX/TX and modem-status handling, handles shared DUART control register mapping, and optionally provides an early boot console-style serial console.

## Important APIs/Data Structures
`struct sbd_port` embeds `struct uart_port`, links to its `struct sbd_duart`, stores the shared control mapping, and tracks TX stopped/initialization state. `struct sbd_duart` owns two side ports, the shared control map base, and a refcount guarding shared resource reservation. `sbd_ops` is the serial-core callback table. Register helpers distinguish per-channel and shared register spaces and apply the SB1 pass-2 workaround when configured.

## Control Flow
`sbd_probe_duarts()` initializes the static port table once based on `soc_type`, assigning map bases, IRQs, UART clock, FIFO size, ops, line numbers, and sysrq capability. Module init calls that probe, registers the UART driver, and adds every initialized port. Startup requests a shared IRQ, drains RX, clears break/input-change state, configures interrupt trigger policy, disables TX, enables RX, and unmasks RX/input interrupts. The IRQ handler loops over enabled per-side interrupt status, dispatching RX drain, modem status handling, and TX refill. Termios drains active TX, disables RX/TX, programs mode, baud clock counter, flow-change interrupt bits, and then restores command state.

## Dependencies
Depends on Sibyte architecture headers for register addresses, IRQ numbers, SoC type, DUART register fields, and minor base. It uses serial core, tty flip buffers, sysrq helpers, MMIO mapping, refcounting, and optional `CONFIG_SERIAL_SB1250_DUART_CONSOLE` plus `CONFIG_SB1_PASS_2_WORKAROUNDS`.

## Integration Points
Registers `sbd_reg` as a `uart_driver` with device name `duart`, major `TTY_MAJOR`, and Sibyte DUART minor base. Console support registers `sbd_console` at `console_initcall()`, maps the port if necessary, initializes hardware defaults, and writes through `uart_console_write()`. Resource management reserves each channel register window and reserves the shared control window once per DUART chip via `map_guard`.

## Risks
The driver is tightly coupled to MIPS Sibyte SoC definitions and static discovery through `soc_type`; incorrect SoC detection changes the number of exposed lines. Shared control-region mapping uses a refcount and manual resource release, so imbalance can affect both DUART sides. Termios mask construction preserves selected old bits and can be hard to audit. The hardware workaround performs extra mode-register reads after register access, so bypassing helpers would reintroduce pass-2 errata risk. Interrupt loops are bounded at 16 passes and RX drains 16 bytes per call, so severe interrupt storms can leave pending work for later interrupts.

## Test/Build Signals
Build coverage requires a valid Sibyte config selecting BCM1x80 or SB1250/BCM112x paths. Runtime signals include correct number of DUART lines for the SoC, MMIO resource reservation/mapping for per-channel and shared registers, console output with `duart`, IRQ-driven RX/TX, modem-status wakeups, termios baud/parity/stop/CS7/CS8/CRTSCTS changes, break handling, pass-2 workaround builds, and clean unload removing ports in reverse order.
