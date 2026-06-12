# Research: sources/linux/drivers/tty/serial/jsm/jsm.h

## Purpose
This header defines the shared data model, constants, register layouts, board-operation interface, debug controls, and cross-file prototypes for the Digi Neo and Classic PCI serial driver.

## Important APIs and Data Structures
`struct board_ops` is the board-specific dispatch table used by shared JSM code for interrupts, UART init/off, termios programming, modem assertion, FIFO flushing, receiver enablement, break handling, XON/XOFF transmission, and TX queue draining. `struct jsm_board` represents a PCI board, including resources, mapped memory, port count, interrupt lock, UART spacing, dividend, and channel pointers. `struct jsm_channel` embeds `struct uart_port` and stores channel flags, termios copies, modem state, read/error ring queues, FIFO trigger levels, counters, and mapped Classic/Neo UART pointers. `struct cls_uart_struct` and `struct neo_uart_struct` describe the memory-mapped UART register layouts.

## Control Flow
The header has no standalone runtime control flow. It establishes how `jsm_driver.c` selects `jsm_cls_ops` or `jsm_neo_ops`, how shared TTY code can call board-specific methods, and how board-specific interrupt handlers move bytes between hardware and `jsm_channel` queues before `jsm_input()` hands data up to TTY.

## Dependencies
It depends on kernel types, TTY, serial core, device definitions, PCI IDs supplied by included kernel headers, and serial register conventions. It declares external functions implemented in other JSM translation units, including `jsm_tty_init()`, `jsm_uart_port_init()`, `jsm_remove_uart_port()`, `jsm_input()`, and `jsm_check_queue_flow_control()`.

## Integration Points
All JSM source files include this header. `jsm_driver.c` consumes PCI device IDs and board types, `jsm_cls.c` consumes Classic register definitions and `jsm_cls_ops`, `jsm_neo.c` consumes Neo register definitions and `jsm_neo_ops`, and `jsm_tty.c` consumes the shared board/channel structures and operation table.

## Risks
Structure layout changes affect all board-specific MMIO accesses and shared TTY code. Queue sizes and masks must remain powers-of-two compatible with head/tail masking. Some constants encode device-specific Exar quirks and must match the Classic/Neo hardware manuals. The debug macro expects a `pdev`-like object whose `dev` member is valid, so misuse can break diagnostics.

## Test and Build Signals
Build signals include successful compilation of all four JSM objects and no unresolved externs. Runtime signals include correct port counts per PCI ID, valid per-channel queues, board ops invoked through the table, modem status and flow-control flags updating in `jsm_channel`, and stable RX/TX across Classic and Neo cards.
