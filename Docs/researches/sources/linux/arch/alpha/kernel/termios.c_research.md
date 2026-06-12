# Research: sources/linux/arch/alpha/kernel/termios.c

## Purpose
Implements Alpha compatibility conversion between legacy user-space `struct termio` and kernel `struct ktermios`. It preserves old ABI behavior while translating canonical/non-canonical control-character layout.

## Important APIs/Data Structures
- `user_termio_to_kernel_termios(struct ktermios *, struct termio __user *)`
- `kernel_termios_to_user_termio(struct termio __user *, struct ktermios *)`
- Data structures: `struct termio`, `struct ktermios`, and `c_cc` control-character arrays.

## Control Flow
`user_termio_to_kernel_termios` copies the user `termio`, merges low 16-bit flag fields into the existing `ktermios`, computes whether canonical mode is active, and remaps `_VEOF`/`_VEOL` to either `VEOF`/`VEOL` or `VMIN`/`VTIME`. The reverse routine zeroes a temporary `termio`, copies kernel flag fields down, re-derives canonical mode, remaps the same control characters back into legacy positions, and finally uses `copy_to_user`.

## Dependencies
- `linux/termios_internal.h` for structure definitions, indices, `copy_from_user`, `copy_to_user`, and error codes.

## Integration Points
- Used by Alpha TTY/ioctl compatibility code when handling legacy `termio` ioctls.
- Bridges user ABI expectations to the generic `ktermios` representation used by the tty core.

## Risks
- The conversions intentionally preserve only low 16-bit fields for flags, so misunderstandings about retained upper bits can cause ABI bugs.
- `termios->c_line = (0xffff0000 & termios->c_lflag) | v.c_line;` reuses `c_lflag` high bits rather than `c_line` state; that is either deliberate Alpha ABI behavior or a suspicious implementation detail worth scrutiny.
- Canonical-mode remapping means bugs affect only some terminal modes and can be hard to detect.

## Test/Build Signals
- Small C file with straightforward compile-time coverage.
- Runtime validation is successful legacy `TCGETA`/`TCSETA`-style behavior, especially `VMIN`/`VTIME` vs `VEOF`/`VEOL` handling.
