# Research: sources/linux/drivers/tty/serial/suncore.c

## Purpose
This file provides shared helper routines for Sun serial drivers. It centralizes dynamic minor-number registration, firmware console matching and default termios parsing, plus Sun serial mouse baud-rate probing helpers.

## Important APIs and Data Structures
Exported APIs are `sunserial_register_minors()`, `sunserial_unregister_minors()`, `sunserial_console_match()`, `sunserial_console_termios()`, `suncore_mouse_baud_cflag_next()`, and `suncore_mouse_baud_detection()`. The static `sunserial_current_minor` tracks allocation from minor 64. `mouse_baud_table[]` cycles between 1200, 2400, 4800, and 9600 baud.

## Control Flow
Minor registration assigns the current minor to a `uart_driver`, increments its port count, registers the driver on first use, and advances the global minor base. Unregistration reverses the count and unregisters the driver when the count reaches zero. Console matching attaches a console to the driver, compares the Open Firmware console node, optionally checks the channel parity implied by `of_console_options`, and installs a preferred console when the kernel command line did not choose one. Termios setup reads firmware properties or fallback strings, parses baud/data/parity/stop fields, and fills `con->cflag`. Mouse detection treats breaks as a sign of incorrect baud and waits for normal bytes or the 0x87 signature before settling.

## Dependencies
The file depends on Linux serial core, console infrastructure, tty termios flags, Open Firmware device nodes and console globals, and exported Sun-specific serial-core consumers.

## Integration Points
SPARC serial drivers such as `sunsu.c`, `sunsab.c`, `sunzilog.c`, and `sunhv.c` use these helpers to share `ttyS` minor space, match firmware-selected consoles, initialize console settings from `/options`, and implement keyboard/mouse baud adaptation.

## Risks
The minor allocator is global and order-dependent; mismatched register/unregister counts can shift visible tty numbering. Console matching relies on firmware node identity and `of_console_options` conventions. Termios parsing assumes comma-separated firmware strings and has limited validation. Mouse baud detection uses static state shared across calls, so it is not per-port.

## Test and Build Signals
Build signals include successful exports consumed by Sun serial drivers. Runtime signals include stable `ttyS` minor numbering, automatic preferred-console setup matching firmware, correct console baud/parity/stop settings from Open Firmware, and working Sun mouse auto-baud recovery after break sequences.
