# Research: sources/linux/tools/perf/trace/beauty/socket.c

## Purpose
Formats socket protocol and socket option level arguments.

## Important APIs/Data Structures
Uses generated `socket.c` arrays for `IPPROTO_*` and `SOL_*`, `syscall_arg__scnprintf_socket_protocol`, and `syscall_arg__scnprintf_socket_level`.

## Control Flow
Protocol decoding is applied only for `AF_INET` and `AF_INET6` domains; other domains use integer formatting. Level decoding special-cases architecture-specific `SOL_SOCKET` and otherwise uses the generated level table.

## Dependencies
Depends on `<sys/socket.h>`, generated socket tables, and syscall argument access to the domain argument.

## Integration Points
Integrated into perf trace socket and setsockopt/getsockopt argument decoding.

## Risks
Protocol meaning is domain-specific; only INET domains get symbolic protocol names here. Architecture-specific `SOL_SOCKET` handling must match target conventions.

## Test/Build Signals
Build signal is generated socket table compilation. Runtime signal is `IPPROTO_TCP` and `SOL_SOCKET` style output when applicable.
