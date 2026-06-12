# Research: sources/linux/tools/perf/trace/beauty/socket_type.c

## Purpose
Formats socket type values including type flags.

## Important APIs/Data Structures
Provides `syscall_arg__scnprintf_socket_type`, known `SOCK_*` type names, and fallback definitions for `SOCK_DCCP`, `SOCK_CLOEXEC`, `SOCK_NONBLOCK`, and `SOCK_TYPE_MASK`.

## Control Flow
The formatter separates base type from flag bits, prints stream/datagram/raw/etc. names, appends close-on-exec and nonblock flags, and preserves unknown residual bits.

## Dependencies
Depends on `<sys/socket.h>` and Linux socket type bit layout.

## Integration Points
Used by perf trace for the `socket()` type argument and related APIs.

## Risks
The fixed low-nibble type mask assumes Linux layout. New socket types or flags require manual additions.

## Test/Build Signals
Build signal is compilation on older headers due to fallbacks. Runtime signal is readable `SOCK_STREAM|SOCK_CLOEXEC` combinations.
