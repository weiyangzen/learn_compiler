# Research: sources/llvm-project/lldb/source/Host/linux/AbstractSocket.cpp

## Purpose
Implements Linux abstract Unix-domain socket behavior by specializing `DomainSocket` name handling.

## Important APIs/Data Structures
- `AbstractSocket` uses `ProtocolUnixAbstract`.
- `GetNameOffset()` returns `1`, reserving the leading NUL byte used by Linux abstract socket addresses.
- `DeleteSocketFile()` is a no-op because abstract sockets do not exist in the filesystem.

## Control Flow
Construction delegates to `DomainSocket`. Name offset and deletion behavior are fixed and simple: callers building sockaddr names skip the first byte, and cleanup never unlinks a path.

## Dependencies
Depends on `lldb/Host/linux/AbstractSocket.h`, `DomainSocket`, and LLVM `StringRef`.

## Integration Points
Used by LLDB when a Unix-domain transport should live in Linux's abstract socket namespace rather than at a filesystem path.

## Risks
This implementation is Linux-specific; abstract socket names are not portable. Cleanup being a no-op is correct for abstract sockets but would leak filesystem sockets if the wrong socket subclass were used.

## Test/Build Signals
Linux socket tests should verify that bound names start with NUL, no filesystem entry is created or removed, and normal domain-socket code interoperates with the offset override.
