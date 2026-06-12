# Research: sources/gcc/libiberty/filedescriptor.c

## Purpose
Supplies a small cross-platform helper for testing whether a file descriptor is valid.

## Important APIs/Data Structures
Exports `is_valid_fd(int fd)`. No custom data structures are defined.

## Control Flow
The implementation selects a platform-specific probe: `_get_osfhandle` on Windows, `fcntl(fd, F_GETFD)` where available, or `dup2(fd, fd)` as a final fallback.

## Dependencies
Depends on `config.h`, `libiberty.h`, `fcntl.h`, and optionally `windows.h`. The Windows path also assumes the CRT descriptor-to-handle bridge is usable.

## Integration Points
Useful anywhere libiberty callers need a cheap validity check before reusing or wrapping an inherited descriptor.

## Risks
The fallback `dup2(fd, fd)` path is a blunt probe and may not be as side-effect-free or portable as `fcntl`. Error details are not preserved; callers only get true/false.

## Test/Build Signals
No self-test exists. Portability is driven entirely by feature macros and target-specific libc/kernel behavior.
