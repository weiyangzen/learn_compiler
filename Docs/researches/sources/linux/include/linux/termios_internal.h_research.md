# Research: sources/linux/include/linux/termios_internal.h

## Purpose
Declares internal conversion helpers between user-visible termios/termio layouts and kernel `struct ktermios`, plus default control-character initialization.

## Important APIs/Data Structures
`INIT_C_CC` defines default control characters for interrupt, quit, erase, kill, EOF, flow control, suspend, reprint, discard, word erase, literal-next, optional delayed suspend, and minimum read count. Conversion APIs include `user_termio_to_kernel_termios()`, `kernel_termios_to_user_termio()`, and termios conversion variants selected by `TCGETS2`.

## Control Flow
TTY ioctl paths copy userspace termios structures into kernel `ktermios`, operate internally, then copy results back to the appropriate user ABI layout.

## Dependencies
The header includes `linux/uaccess.h` and architecture termios definitions from `asm/termios.h`.

## Integration Points
TTY core, line disciplines, and architecture-specific terminal ABIs rely on this header to normalize legacy `termio`, `termios`, and optional `termios2` structures.

## Risks
ABI layout differs by architecture and `TCGETS2` availability. User pointers require careful copy handling. Incorrect default control characters change terminal behavior globally.

## Test/Build Signals
Compile architectures with and without `TCGETS2` and `VDSUSP`. TTY ioctl tests should round-trip termio/termios structures and verify default control-character initialization.
