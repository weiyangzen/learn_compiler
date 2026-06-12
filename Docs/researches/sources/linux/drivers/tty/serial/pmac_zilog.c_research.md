# Research: sources/linux/drivers/tty/serial/pmac_zilog.c

## Purpose

`pmac_zilog.c` implements the PowerMac Z85c30/ESCC serial driver. It supports early probing for serial console, macio or platform registration depending on PowerMac configuration, serial-core tty ports, interrupt-driven RX/TX for paired Zilog channels, IrDA/internal-modem detection, SCC power management, console output, and optional polling.

## Important APIs and Data Structures

The file uses `struct uart_pmac_port` from `pmac_zilog.h` for each channel. Global `pmz_ports[MAX_ZS_PORTS]` stores up to four channels, and `pmz_ports_count` determines the serial-core driver size. `pmz_uart_reg` registers the tty driver as either `ttyS` or `ttyPZ` depending on `CONFIG_SERIAL_PMACZILOG_TTYS`.

The serial-core operations are in `pmz_pops`, covering modem control, TX/RX control, startup/shutdown, termios, type, resource hooks, verification, and optional polling. Hardware programming uses shadow register arrays in `uap->curregs`, with `pmz_load_zsregs()` writing the SCC in a safe order and `pmz_maybe_update_regs()` deferring updates when TX is active.

## Control Flow

Initialization starts with an OF-based direct probe via `pmz_probe()` when no ports have been discovered, then `pmz_register()` registers the UART driver, then either `macio_register_driver()` or `platform_driver_register()` registers the bus driver. On PowerMac, `pmz_attach()` matches `ch-a` and `ch-b` nodes, finds the early-probed port, requests macio resources when possible, sets device data, and calls `uart_add_one_port()`.

Port startup marks the channel open, powers up and initializes SCC hardware if it is not a console, requests a shared IRQ, optionally delays for power stabilization, resets IrDA state, and enables channel interrupts. `pmz_interrupt()` reads channel-A interrupt-pending register R3, dispatches channel A and channel B status/RX/TX handlers under each port lock, acknowledges in-service state, and pushes tty flip buffers after RX.

Receive processing reads R1 and data, clears errors, applies parity masks, handles break/sysrq, updates tty counters, inserts tty flip characters, and records overruns. Transmit processing handles console-busy checks, deferred register reloads, stopped TX, `x_char`, normal tty FIFO bytes, wakeups, and TX interrupt acknowledgement. Termios conversion maps Linux cflags/iflags and baud into Zilog register shadows, including special IrDA codec setup for supported SIR rates.

## Dependencies

The file depends on Linux serial core, tty flip buffers, OF address/IRQ parsing, console support, delays, sysrq, mutex/bit operations, and `pmac_zilog.h`. Under `CONFIG_PPC_PMAC` it also depends on PMU, ADB, macio, and PowerMac feature calls; otherwise it uses a platform driver named `scc`.

Build-time behavior changes with `CONFIG_PPC_PMAC`, `CONFIG_SERIAL_PMACZILOG_TTYS`, `CONFIG_SERIAL_PMACZILOG_CONSOLE`, `CONFIG_CONSOLE_POLL`, `CONFIG_MAGIC_SYSRQ`, and `CONFIG_SERIAL_CORE_CONSOLE`.

## Integration Points

On PowerMac, OF nodes named `ch-a` and `ch-b` match `pmz_match[]`; `pmz_init_port()` maps resources directly from the device tree early so console setup can run before macio attach. `pmz_attach()` later binds the pre-probed port to the macio device and serial core.

Console integration uses `pmz_console`, `console_initcall(pmz_console_init)`, and `uart_console_device`. The serial core interacts through `pmz_pops`. Power management uses macio suspend/resume callbacks for PowerMac builds and SCC power helpers for startup/shutdown.

## Risks

The Zilog hardware requires precise register write ordering. Reprogramming while TX is active is deferred through `PMACZILOG_FLAG_REGS_HELD`, and mistakes can corrupt transmission. The shared IRQ handler services both channels from channel-A status, so mate-port setup and channel flags must be correct.

Early probing, console setup, and later bus attach share the same static port array, which creates ordering risk around mapped resources, spinlock initialization, and console flags. IrDA setup uses command-mode handshakes, polling delays, and baud remapping; unsupported dongle versions or drain timeouts can leave the port in a degraded state. The driver explicitly rejects user changes to divisor/IRQ through `verify_port()`.

## Test and Build Signals

Build coverage should include PowerMac macio builds, non-PowerMac platform builds, console and non-console builds, ttyS compatibility naming, and console polling. OF probing should cover `ch-a`/`ch-b` nodes, `AAPL,connector`, `slot-names`, missing Gatwick IRQ fixups, and modem/IrDA detection.

Runtime validation should cover early console setup, normal console writes, shared IRQ handling for both channels, RX errors and breaks, TX while register updates are pending, termios baud and parity changes, IrDA baud setup paths, startup/shutdown power transitions, suspend/resume, and module unload cleanup of mapped ports and serial-core registration.
