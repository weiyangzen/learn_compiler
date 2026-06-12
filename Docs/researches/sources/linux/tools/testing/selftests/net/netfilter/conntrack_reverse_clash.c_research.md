# Research: sources/linux/tools/testing/selftests/net/netfilter/conntrack_reverse_clash.c

## Purpose
`conntrack_reverse_clash.c` detects erroneous source port translation for UDP flows with NAT null bindings. It creates bidirectional loopback UDP traffic between two local addresses and fails if peer source ports change.

## Important APIs/Data Structures
The helper uses two UDP sockets bound to `127.0.0.11:56789` and `127.0.0.12:56790`, one parent and one child process, a fixed payload length `512`, and a five-second runtime. `die_port()` reports mismatched source port observations.

## Control Flow
The program binds both sockets, forks, and both processes repeatedly send to the opposite socket and receive from the paired socket. The child expects packets from port `56789`; the parent expects packets from port `56790`. The parent waits for the child and returns its status.

## Dependencies
It depends on IPv4 loopback aliases working in the namespace and any NAT setup supplied externally. It uses only standard socket and process APIs.

## Integration Points
`conntrack_reverse_clash.sh` installs nftables NAT rules that create NAT null bindings and runs this helper while flushing conntrack.

## Risks
The helper assumes loopback routes for `127.0.0.11` and `127.0.0.12`. Receive timeouts can turn traffic loss into hard errors.

## Test/Build Signals
Exit `0` means no unexpected port rewrite occurred. A failure prints `Port number changed...` or a socket error and exits nonzero.
