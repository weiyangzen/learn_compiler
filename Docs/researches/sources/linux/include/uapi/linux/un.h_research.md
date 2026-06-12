# Research: sources/linux/include/uapi/linux/un.h

## Purpose
This header exports the Linux Unix-domain socket address layout and a socket ioctl for opening the underlying socket file.

## Important APIs/Data Structures
`UNIX_PATH_MAX` fixes `sun_path` at 108 bytes. `struct sockaddr_un` contains `sun_family` and `sun_path`. `SIOCUNIXFILE` is defined from `SIOCPROTOPRIVATE` for opening a socket file with `O_PATH`.

## Control Flow
Userspace passes `sockaddr_un` to Unix-domain socket bind/connect calls. For supported sockets, `SIOCUNIXFILE` can be used to retrieve an O_PATH reference to the socket file.

## Dependencies
It includes `linux/socket.h` for socket family and ioctl base definitions.

## Integration Points
It is used by Unix-domain socket clients, servers, diagnostics, and filesystem-based socket management.

## Risks
Path length and null-termination behavior are ABI-sensitive. Abstract sockets also use `sun_path` but are not pathname strings in the usual sense.

## Test/Build Signals
Build signals include successful inclusion with socket headers. Runtime signals include bind/connect with pathname and abstract addresses and expected ioctl behavior for filesystem sockets.
