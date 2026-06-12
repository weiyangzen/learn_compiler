# Research: sources/linux/arch/x86/boot/tty.c

## Purpose
Implements the minimal BIOS and serial console I/O routines used by the real-mode setup environment, plus a few simple keyboard and timeout helpers for menus.

## Important APIs/Data Structures
- `serial_putchar`, `bios_putchar`, `putchar`, and `puts` are the setup-time output primitives.
- `gettime` reads the BIOS clock seconds value for coarse timeouts.
- `getchar`, `kbd_pending`, `kbd_flush`, and `getchar_timeout` implement menu/interactive keyboard input.

## Control Flow
`putchar` writes through BIOS INT 10h and mirrors to the early serial port when configured, normalizing `\n` into CRLF. Menu code uses `kbd_flush` to clear pending keys, then `getchar_timeout` repeatedly polls BIOS keyboard status while counting down with BIOS time-of-day seconds. The result is a primitive but self-contained interactive terminal environment for setup menus.

## Dependencies
Depends on `boot.h`, BIOS interrupt helpers, and the `early_serial_base` initialized by `console_init` in `early_serial_console.c`.

## Integration Points
Used by `printf.c`, video menu code, CPU diagnostics, and general setup messaging. It is the common console layer for the 16-bit setup phase.

## Risks
The timeout granularity is coarse and depends on BIOS clock behavior. BIOS text and keyboard services are also firmware-dependent, so weird firmware can break interaction before the protected-mode jump.

## Test/Build Signals
Build signal is straightforward setup-object linkage. Runtime signals are visible setup text output and working keyboard-driven video-mode selection.
