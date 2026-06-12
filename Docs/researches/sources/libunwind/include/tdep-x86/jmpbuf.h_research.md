# Research: sources/libunwind/include/tdep-x86/jmpbuf.h

## Purpose
Defines x86 `jmp_buf` indexes for both Linux and FreeBSD libc layouts.

## Important APIs/Data Structures
- Linux path defines `JB_SP`, `JB_RP`, `JB_MASK_SAVED`, `JB_MASK`.
- FreeBSD path defines alternate values for the same slots.

## Control Flow
Compile-time control flow selects the layout based on `__linux__` versus `__FreeBSD__`.

## Dependencies
- Depends on target OS preprocessor macros and their corresponding libc `jmp_buf` layouts.

## Integration Points
- Pulled in via `include/tdep/jmpbuf.h` for x86 targets.

## Risks
- OS-specific branching means new platforms or libc variants need explicit definitions.
- Wrong branch selection corrupts saved-state recovery immediately.

## Test/Build Signals
- Build signal: both Linux and FreeBSD x86 configurations compile with a valid set of indexes.
- Runtime signal: saved SP, return address, and signal-mask handling match the platform's `jmp_buf`.
