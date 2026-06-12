# Research: sources/linux/drivers/s390/char/sclp_tty.c

## Purpose
Implements the SCLP line-mode tty driver, including output buffering through `sclp_rw` and input parsing from SCLP operator command/message events.

## Important APIs/Data Structures
Global state includes `sclp_port`, `sclp_tty_driver`, free/outqueue page lists, current `sclp_buffer`, delayed flush timer, small put-char buffer, and case-conversion mode. TTY operations include open, close, write, put_char, flush_chars, write_room, chars_in_buffer, and flush_buffer. Registers `sclp_input_event` for OPCMD and PMSGCMD receives.

## Control Flow
Init checks machine/console mode and line-mode support, initializes `sclp_rw`, allocates DMA pages, registers the SCLP input event, creates and registers one system tty driver. Output paths collect chars, format through `sclp_write()`, emit buffers, recycle pages in callbacks, and wake the tty. Input receiver parses nested GDS vectors to self-defined text, handles EBCDIC case switching and conversion, then feeds tty flip buffers with optional automatic newline.

## Dependencies
Depends on tty core, `ctrlchar`, SCLP core, `sclp_rw`, EBCDIC tables, timers, spinlocks, machine/console macros, and line discipline flip buffers.

## Integration Points
Provides `sclp_tty_driver` used by `sclp_con.c` for console device mapping. Exposes line-mode SCLP input/output as tty major 4 minor 64.

## Risks
There is one global tty instance. Output may return short writes when no page is available and `may_fail` is true. Input GDS parsing assumes well-formed vector lengths.

## Test/Build Signals
Runtime signals include registered `sclp_line` tty, visible operator input, case conversion on VM, tty wakeups after output completion, and no initialization on unsupported console modes.
