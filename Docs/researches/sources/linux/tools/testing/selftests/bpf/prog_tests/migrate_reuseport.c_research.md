# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/migrate_reuseport.c

## Purpose
Exercises BPF-assisted migration of child sockets between `SO_REUSEPORT` TCP listeners across IPv4/IPv6 and TCP states. It validates migration during listener close, SYN-ACK timer handling, and ACK completion paths.

## Important APIs/data structures
Uses `test_migrate_reuseport.skel.h`, `reuseport_map`, `migrate_map`, `SO_ATTACH_REUSEPORT_EBPF`, optional XDP `drop_ack`, epoll, TCP Fast Open sysctl `/proc/sys/net/ipv4/tcp_fastopen`, and arrays of five server and twenty-five client fds.

## Control flow
For each of eight test cases, `run_test()` optionally enables Fast Open, starts five reuseport servers with the BPF reuseport selector attached to the first, optionally attaches XDP to drop final ACKs, creates clients, activates the migration target listener, fills maps, and performs a shutdown/listen migration dance. It may sleep for SYN-ACK timer expiry or pass ACKs by destroying the XDP link, then accepts all clients on the target listener and validates both userspace and BPF migration counts.

## Dependencies
Requires local IPv4/IPv6 TCP, reuseport eBPF attach, XDP on loopback, Fast Open sysctl write access for fastopen cases, epoll, and the generated skeleton.

## Integration points
Connects BPF reuseport selection, kernel request-socket migration, XDP packet dropping, TCP Fast Open, and listener lifecycle behavior.

## Risks
The test mutates a global TCP Fast Open sysctl and must restore it. Timing around SYN-ACK expiration and ACK dropping is sensitive. It is serial because shared loopback and sysctl state would conflict with parallel tests.

## Test/build signals
A pass requires all clients accepted on the target, payload `Hello World` preserved, and the BPF-side migration counter matching `NR_CLIENTS` for the state-specific path.
