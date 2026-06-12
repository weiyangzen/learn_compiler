# Research: sources/linux/include/uapi/asm-generic/poll.h

## Purpose
Defines poll event bit definitions and the generic struct pollfd layout. As an `include/uapi/asm-generic` header, it is part of the user-visible ABI baseline that architectures may include directly or wrap through `asm/...` headers.

## Important APIs/Data Structures
The file exports 16 macro definitions, including object-like constants such as `POLLIN`, `POLLPRI`, `POLLOUT`, `POLLERR`, `POLLHUP`, `POLLNVAL`, `POLLRDNORM`, `POLLRDBAND`, `POLLWRNORM`, `POLLWRBAND`, `POLLMSG`, `POLLREMOVE`, `POLLRDHUP`, `POLLFREE`, `POLL_BUSY_LOOP` and function-like helpers such as none. Referenced or declared structures include `pollfd`. The dominant constant prefixes are `POLLIN` (1), `POLLPRI` (1), `POLLOUT` (1), `POLLERR` (1), `POLLHUP` (1), `POLLNVAL` (1), `POLLRDNORM` (1), `POLLRDBAND` (1).

Substantive local helper macros/constants:
- `__ASM_GENERIC_POLL_H` = `(empty replacement)`
- `POLLIN` = `0x0001`
- `POLLPRI` = `0x0002`
- `POLLOUT` = `0x0004`
- `POLLERR` = `0x0008`
- `POLLHUP` = `0x0010`
- `POLLNVAL` = `0x0020`
- `POLLRDNORM` = `0x0040`
- `POLLRDBAND` = `0x0080`
- `POLLWRNORM` = `0x0100`
- `POLLWRBAND` = `0x0200`
- `POLLMSG` = `0x0400`
- `POLLREMOVE` = `0x1000`
- `POLLRDHUP` = `0x2000`
- `POLLFREE` = `(__force __poll_t)0x4000`
- `POLL_BUSY_LOOP` = `(__force __poll_t)0x8000`

## Control Flow
There is no runtime control flow. The header contributes C preprocessor constants, typedef-facing declarations, and structure layouts that user programs and kernel UAPI compatibility code compile against. Conditional blocks, where present, select architecture word-size or compatibility layout at preprocessing time.

## Dependencies
Direct includes are none. The header may be included through architecture-specific `asm/` wrappers, libc header generation, or other exported Linux UAPI headers.

## Integration Points
Primary consumers are user-space programs, libc implementations, strace/perf-like tooling, and kernel syscall or ioctl interfaces that must agree with these constants and layouts. Architecture ports integrate it by reusing the generic header or overriding selected definitions in arch-specific UAPI headers.

## Risks
These values and layouts are ABI. Renumbering constants, changing structure member order or size, altering word-size conditionals, or replacing empty generic fallbacks with noncompatible definitions can break compiled user programs and cross-architecture header installation. Translators should preserve comments and conditional guards that document ABI quirks.

## Test/Build Signals
Useful signals include `make headers_install`, compiling small user-space include tests against the installed headers, architecture cross-builds that route through asm-generic wrappers, and ABI-oriented tests for syscalls/ioctls using the constants from `poll.h`.
