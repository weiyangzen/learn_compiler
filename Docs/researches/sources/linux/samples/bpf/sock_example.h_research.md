# Research: sources/linux/samples/bpf/sock_example.h

## Purpose
Provides a helper to open and bind a raw packet socket to a named network interface for socket-filter BPF samples.

## Important APIs/Data Structures
Defines `static inline int open_raw_sock(const char *name)` using `struct sockaddr_ll` and `ETH_P_ALL`.

## Control Flow
The helper creates a nonblocking close-on-exec raw packet socket, resolves the interface index with `if_nametoindex`, binds to all Ethernet protocols, and returns the socket fd or `-1` on errors.

## Dependencies
Depends on packet sockets, `net/if.h`, Linux ethernet/packet headers, and privileges for `SOCK_RAW`.

## Integration Points
Included by `sock_example.c`, `fds_example.c`, and `sockex*_user.c` samples to attach socket filters to loopback.

## Risks
It prints errors but does not distinguish unknown interface from bind failure in return codes. Callers often assert fd success.

## Test/Build Signals
Successful samples should bind to `lo` and attach BPF programs with `SO_ATTACH_BPF`.
