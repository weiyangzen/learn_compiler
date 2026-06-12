# Research: sources/linux/include/uapi/asm-generic/ioctls.h

## Purpose
Defines generic terminal, console, line-discipline, and serial ioctl command numbers. As an `include/uapi/asm-generic` header, it is part of the user-visible ABI baseline that architectures may include directly or wrap through `asm/...` headers.

## Important APIs/Data Structures
The file exports 87 macro definitions, including object-like constants such as `TCGETS`, `TCSETS`, `TCSETSW`, `TCSETSF`, `TCGETA`, `TCSETA`, `TCSETAW`, `TCSETAF`, `TCSBRK`, `TCXONC`, `TCFLSH`, `TIOCEXCL`, `TIOCNXCL`, `TIOCSCTTY`, `TIOCGPGRP`, `TIOCSPGRP`, plus 70 more and function-like helpers such as none. Referenced or declared structures include `termios2`, `serial_iso7816`. The dominant constant prefixes are `TIOCPKT` (9), `TCGETS` (1), `TCSETS` (1), `TCSETSW` (1), `TCSETSF` (1), `TCGETA` (1), `TCSETA` (1), `TCSETAW` (1).

Substantive local helper macros/constants:
- `__ASM_GENERIC_IOCTLS_H` = `(empty replacement)`
- `TCGETS` = `0x5401`
- `TCSETS` = `0x5402`
- `TCSETSW` = `0x5403`
- `TCSETSF` = `0x5404`
- `TCGETA` = `0x5405`
- `TCSETA` = `0x5406`
- `TCSETAW` = `0x5407`
- `TCSETAF` = `0x5408`
- `TCSBRK` = `0x5409`
- `TCXONC` = `0x540A`
- `TCFLSH` = `0x540B`
- `TIOCEXCL` = `0x540C`
- `TIOCNXCL` = `0x540D`
- `TIOCSCTTY` = `0x540E`
- `TIOCGPGRP` = `0x540F`
- ... 71 additional macro definitions in the same header

## Control Flow
There is no runtime control flow. The header contributes C preprocessor constants, typedef-facing declarations, and structure layouts that user programs and kernel UAPI compatibility code compile against. Conditional blocks, where present, select architecture word-size or compatibility layout at preprocessing time.

## Dependencies
Direct includes are `<linux/ioctl.h>`. The header may be included through architecture-specific `asm/` wrappers, libc header generation, or other exported Linux UAPI headers.

## Integration Points
Primary consumers are user-space programs, libc implementations, strace/perf-like tooling, and kernel syscall or ioctl interfaces that must agree with these constants and layouts. Architecture ports integrate it by reusing the generic header or overriding selected definitions in arch-specific UAPI headers.

## Risks
These values and layouts are ABI. Renumbering constants, changing structure member order or size, altering word-size conditionals, or replacing empty generic fallbacks with noncompatible definitions can break compiled user programs and cross-architecture header installation. Translators should preserve comments and conditional guards that document ABI quirks.

## Test/Build Signals
Useful signals include `make headers_install`, compiling small user-space include tests against the installed headers, architecture cross-builds that route through asm-generic wrappers, and ABI-oriented tests for syscalls/ioctls using the constants from `ioctls.h`.
