# Research: sources/linux/tools/arch/sparc/include/uapi/asm/errno.h

## Purpose
This UAPI header defines SPARC errno numbers following the SunOS numbering scheme plus Linux extensions.

## Important APIs/Data Structures
- Includes `<asm-generic/errno-base.h>`.
- Defines socket/network errors beginning at `EINPROGRESS = 36` and related values through host/network errors.
- Defines SunOS-related names such as `EPROCLIM` and `ERREMOTE`.
- Adds stream, library, key, robust mutex, rfkill, and hardware poison errors through `EHWPOISON = 135`.
- Defines aliases such as `EWOULDBLOCK EAGAIN` and `EFSBADCRC EBADMSG`.

## Control Flow
There is no runtime flow. This is a numeric ABI table.

## Dependencies
It depends on generic base errno values for the low common range.

## Integration Points
SPARC syscall decoders, trace/perf tools, and userspace ABI consumers rely on these architecture-specific values.

## Risks
SPARC values differ from generic Linux and are intentionally SunOS-compatible. Replacing them with generic errno definitions would break ABI decoding.

## Test/Build Signals
Successful SPARC UAPI builds and checks for representative values such as `ENOSYS = 90` and `EDEADLOCK = 108` are expected.
