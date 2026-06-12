# Research: sources/linux/drivers/tty/serial/sunzilog.c

## Purpose
This file implements the Sun Zilog Z8530/ESCC serial driver for SPARC systems. It supports paired channel devices, normal serial TTY ports, keyboard/mouse serio ports, console output, shared IRQ handling across chips, firmware console matching, and Zilog register programming with platform-specific access delays.

## Important APIs and Data Structures
`struct uart_sunzilog_port` wraps `struct uart_port` with an IRQ chain pointer, cached write registers, flags, cflag, parity mask, previous modem status, and optional serio state. `sunzilog_pops` supplies serial-core callbacks, while `sunzilog_reg`, `sunzilog_port_table`, `sunzilog_chip_regs`, and `sunzilog_irq_chain` manage global registration. Key routines include `read_zsreg()`, `write_zsreg()`, `__load_zsregs()`, `sunzilog_interrupt()`, `sunzilog_receive_chars()`, `sunzilog_transmit_chars()`, `sunzilog_set_termios()`, `sunzilog_init_hw()`, and `zs_probe()`.

## Control Flow
Module init counts `zs` nodes, allocates channel tables, registers `ttyS` minors for non-keyboard/mouse chips, registers the platform driver, and requests the shared IRQ if present. Probe maps each chip, initializes channel A and B, marks keyboard/mouse channels when firmware says so, initializes hardware registers, registers normal UART ports, or registers serio devices. The shared interrupt walks the channel chain, reads pending bits from channel A register R3, dispatches RX, external status, and TX events for both channels, and pushes flip buffers. Termios computes BRG values and cached register fields, then updates hardware immediately or defers while TX is active.

## Dependencies
The file depends on `sunzilog.h`, serial core, tty flip buffers, SPARC Open Firmware resources, `suncore` helpers, console infrastructure, optional serio support, shared IRQs, byte MMIO accessors, and SPARC32/SPARC64 timing differences.

## Integration Points
It binds Open Firmware nodes named `zs`, creates `ttyS` ports through Sun minor allocation, supports `CONFIG_SERIAL_SUNZILOG_CONSOLE`, handles Sun keyboard/mouse channels through serio, and uses `suncore` for firmware console termios and mouse baud cycling.

## Risks
Zilog register access requires strict delays and write synchronization; removing those can break older Sun hardware. Register updates may be deferred during active transmit, so cached state must remain coherent. Shared interrupt handling assumes channel-pair ordering and a valid IRQ chain. Console ports are kept initialized even when normal startup/shutdown is skipped. A small logic typo in modem status delta tests would be hard to spot because the chip only reports that a line changed, not which one.

## Test and Build Signals
Build signals include `CONFIG_SERIAL_SUNZILOG`, optional `CONFIG_SERIO`, `CONFIG_CONSOLE_POLL`, and console support. Runtime signals include detection of Zilog chips, `ttyS` port registration, keyboard/mouse serio registration, shared IRQ handling for both channels, console output, break/sysrq behavior, termios baud changes, ESCC FIFO detection, and clean platform removal.
