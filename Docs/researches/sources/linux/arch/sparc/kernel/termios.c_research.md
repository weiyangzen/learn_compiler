# Research: sources/linux/arch/sparc/kernel/termios.c

## Purpose
This file implements SPARC termios/termio ABI translation helpers. It converts between kernel `ktermios` state and the older userspace `termio`, `termios`, and `termios2` layouts while preserving the SPARC-compatible interpretation of control characters under canonical and non-canonical modes.

## Important APIs/data structures
- Conversion helpers:
  - `kernel_termios_to_user_termio()`
  - `user_termios_to_kernel_termios()`
  - `kernel_termios_to_user_termios()`
  - `user_termios_to_kernel_termios_1()`
  - `kernel_termios_to_user_termios_1()`
- Compatibility indices: `_VMIN` and `_VTIME`.
- Key structures: `struct ktermios`, `struct termio`, `struct termios`, `struct termios2`.

## Control flow
- Kernel-to-user conversion copies scalar flag fields, line discipline, and control-character arrays, then rewrites `_VMIN/_VTIME` or `VEOF/VEOL` slots depending on `ICANON`.
- User-to-kernel conversion fetches scalar fields and control-character arrays from userspace, then resolves the canonical vs non-canonical dual-use slots into `ktermios`’ internal `VMIN/VTIME` or `VEOF/VEOL` positions.
- `termios2` conversions additionally handle `c_ispeed` and `c_ospeed`.

## Dependencies
- Generic termios internal helpers and user-access primitives from `<linux/termios_internal.h>`.

## Integration points
- These helpers are used by tty/ioctl code paths that must translate between generic kernel termios state and SPARC userspace ABI representations.
- The dual-slot behavior is explicitly preserved for SysV/OSF/1 compatibility.

## Risks
- ABI translation bugs are subtle and user-visible only through tty behavior, especially canonical-mode editing or timeout/minimum-byte reads.
- The code relies on `copy_from_user`/`copy_to_user` plus individual `get_user`/`put_user` operations; partial failures accumulate and must be handled by callers.

## Test/build signals
- Build signal is simple C compilation.
- Runtime validation requires tty ioctl coverage for both legacy `termio` and modern `termios2` paths, especially `ICANON` toggling with `VMIN/VTIME` behavior.
