# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_syscall_generic.inc

## Purpose
This include file provides the generic fallback definitions for low-level syscall invocation naming and error detection when a platform does not supply architecture-specific inline-assembly wrappers.

## Important APIs/Data Structures
- `SYSCALL(name)`: macro that maps symbolic syscall names to either `SYS_` or `__NR_` constants depending on the platform.
- `internal_syscall`: macro alias to `syscall` or `__syscall` on selected BSD/Apple targets.
- `internal_iserror(uptr retval, int *rverrno)`: generic error decoder that treats `-1` as failure and reads `errno`.

## Control Flow
- For NetBSD, the file intentionally skips the generic syscall-name and function aliases because that platform uses libc syscall wrappers directly.
- On FreeBSD, Apple, and Solaris, `SYSCALL(name)` expands to `SYS_name`; on most other targets it expands to `__NR_name`.
- `internal_iserror` performs libc-style error detection rather than raw-kernel-style negative return decoding.

## Dependencies
- Requires a surrounding translation unit to provide `errno`, `uptr`, and, when used, the libc `syscall` or `__syscall` symbol.
- Conditioned on sanitizer platform macros such as `SANITIZER_NETBSD`, `SANITIZER_FREEBSD`, `SANITIZER_APPLE`, and `SANITIZER_SOLARIS`.

## Integration Points
- Included from platform-specific internal syscall support code in sanitizer runtime sources.
- Serves as the baseline alternative to the Linux architecture-specific `.inc` files that issue raw syscalls directly.

## Risks
- The generic `internal_iserror` assumes libc syscall conventions; mixing it with raw-kernel return conventions would mis-handle errors.
- Macro-based adaptation makes the include-order and surrounding platform definitions important.

## Test/Build Signals
- The file is intentionally tiny and macro-centric, so successful compilation on each supported target is the main validation signal.
- The NetBSD exclusion is an explicit portability marker showing that not all platforms can share the same low-level syscall path.
