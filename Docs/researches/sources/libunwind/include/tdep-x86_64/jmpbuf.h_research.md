# Research: sources/libunwind/include/tdep-x86_64/jmpbuf.h

## Purpose
Defines x86_64 `jmp_buf` slot indexes for Linux/Solaris and FreeBSD layouts.

## Important APIs/Data Structures
- Linux/Solaris path defines `JB_SP`, `JB_RP`, `JB_MASK_SAVED`, `JB_MASK`.
- FreeBSD path provides alternate SP/RP slots and a special convention that pretends the mask is always saved.

## Control Flow
Compile-time branching selects layout constants by target OS.

## Dependencies
- Depends on `__linux__`, `__sun`, or `__FreeBSD__`.

## Integration Points
- Included by `tdep/jmpbuf.h` for x86_64 builds.
- Used when unwinding reconstructs state from `jmp_buf`.

## Risks
- FreeBSD semantics are partially synthetic according to the comment, which may hide edge cases.
- libc layout changes require explicit updates.

## Test/Build Signals
- Build signal: each supported OS configuration compiles with a full set of indexes.
- Runtime signal: SP/RP and signal-mask handling match actual `jmp_buf` contents on each OS.
