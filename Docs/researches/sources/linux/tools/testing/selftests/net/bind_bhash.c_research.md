# Research: sources/linux/tools/testing/selftests/net/bind_bhash.c

## Purpose
This C benchmark measures how long a bind takes when a port's bind hash table is heavily populated by many `SO_REUSEPORT` sockets.

## Important APIs/Data Structures
Constants `MAX_THREADS=600` and `MAX_CONNECTIONS=40` define up to 24,000 sockets. Globals store setup address, bind target address, port, IPv6 mode, result status, and `fd_array`. Important functions are `bind_socket()` and `setup()`.

## Control Flow
`main()` parses `<port> <ipv6|ipv4> <bind-addr>`, chooses loopback setup address, creates a listener bound with `SO_REUSEPORT`, then starts many threads. Each thread binds 40 more sockets to the same setup address/port with reuseport. After all joins, it times one final bind to the same port on the requested different address and prints elapsed CPU time.

## Dependencies
It depends on pthreads, `getaddrinfo`, IPv4/IPv6 loopback availability, high file descriptor limits, and socket bind semantics. The top-level Makefile links it with `-lpthread`.

## Integration Points
`bind_bhash.sh` creates a namespace, raises `ulimit -n`, and runs this binary. It is listed as a generated file by the net Makefile.

## Risks
The cleanup nested loop has a likely bug: the inner loop condition/increment uses `i` instead of `j`, so cleanup may not close as intended. Large thread/fd counts can exceed system limits.

## Test/Build Signals
Success prints `time spent = <seconds>`. Failures appear as socket, getaddrinfo, setsockopt, bind, listen, or resource-limit errors.
