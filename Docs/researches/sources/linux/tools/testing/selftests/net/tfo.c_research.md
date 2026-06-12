# Research: sources/linux/tools/testing/selftests/net/tfo.c

## Purpose

`tfo.c` is a small helper binary for the passive TCP Fast Open selftest. It can run as a server that enables passive TFO, accepts one connection, reads the early data, records the accepted socket's `SO_INCOMING_NAPI_ID`, or as a client that sends data with `MSG_FASTOPEN`.

## Important APIs/Data Structures

- Global configuration variables hold the selected mode, port, output path, and `sockaddr_in6` address.
- `parse_address` accepts IPv6 addresses and falls back to IPv4 by constructing an IPv4-mapped IPv6 address.
- `run_server` uses `socket(AF_INET6, SOCK_STREAM)`, `SO_REUSEADDR`, `TCP_FASTOPEN`, `bind`, `listen`, `accept`, `getsockopt(SO_INCOMING_NAPI_ID)`, `read`, and `fprintf`.
- `run_client` uses `sendto(..., MSG_FASTOPEN, ...)` on an unconnected TCP socket to send the first payload in the SYN path.
- `parse_opts` accepts `-s`, `-c`, `-h`, `-p`, and `-o`.

## Control Flow

`main` parses options and dispatches to server or client mode. In server mode, the program opens the requested output file, creates an IPv6 TCP listener bound to wildcard address and the configured port, enables passive TCP Fast Open with a queue length of 32, accepts one connection, reads from it, writes the incoming NAPI ID to the output file, and closes the sockets. In client mode, it parses the target address, creates an IPv6 socket, and sends `"Hello, world!"` with `MSG_FASTOPEN`.

## Dependencies

The helper depends on libc socket APIs and Linux-specific constants from `<netinet/tcp.h>` and socket options such as `TCP_FASTOPEN`, `MSG_FASTOPEN`, and `SO_INCOMING_NAPI_ID`. It is intended to be compiled by the networking selftests build and executed by `tfo_passive.sh`.

## Integration Points

The direct integration point is `tfo_passive.sh`, which launches `./tfo -s` inside a server namespace and `./tfo -c` inside a client namespace. Kernel integration points are TCP Fast Open passive accept handling and propagation of NAPI ID metadata to accepted sockets.

## Risks

The server requires `-o`; otherwise `fopen(cfg_outfile, "w")` will fail or dereference a null path. The program does not enforce that exactly one of client/server mode is supplied beyond conflict checks, so no mode exits successfully without doing work. IPv4 handling stores IPv4 bytes in the last word of an IPv6 address and manually writes the mapped prefix; portability depends on Linux/glibc address layout assumptions.

## Test/Build Signals

Build success produces the `tfo` executable used by the shell test. Runtime failure uses `error(1, errno, ...)`, yielding a nonzero exit and an explanatory message. The main functional signal is the server output file containing a nonzero NAPI ID.
