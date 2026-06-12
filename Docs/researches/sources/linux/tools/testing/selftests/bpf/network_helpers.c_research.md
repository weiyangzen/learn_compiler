# Research: sources/linux/tools/testing/selftests/bpf/network_helpers.c

## Purpose

`network_helpers.c` implements reusable networking utilities for BPF selftests. It creates servers and clients, manages network namespaces, opens tun/tap devices, sends and receives test traffic, attaches TC programs, inspects or updates ring settings, and optionally records packet traffic with libpcap.

## Important APIs and Data Structures

The file exports packet templates `pkt_v4` and `pkt_v6`, socket helpers such as `settimeo()`, `start_server*()`, `connect_to_*()`, `client_socket()`, `fastopen_connect()`, and `free_fds()`, namespace helpers `make_netns()`, `remove_netns()`, `open_netns()`, and `close_netns()`, device helpers `open_tuntap()`, `get_hw_ring_size()`, and `set_hw_ring_size()`, data path helper `send_recv_data()`, and TC helper `tc_prog_attach()`. Traffic monitor support uses `struct tmonitor_ctx` and libpcap callbacks when compiled with `TRAFFIC_MONITOR`.

## Control Flow

Socket helpers normalize address creation through `make_sockaddr()`, configure timeouts, bind/listen or connect, and preserve errno on cleanup. Namespace helpers shell out to `ip netns`, open namespace file descriptors, and use `setns()` through an `nstoken` to restore the original namespace. `send_recv_data()` starts a server thread that accepts/receives/sends while the client side sends and reads a byte count. TC attach creates a clsact hook and attaches ingress/egress programs. Traffic monitoring creates a pcap handle, runs a capture thread, decodes IPv4/IPv6/TCP/UDP metadata, writes pcaps, and stops/releases resources.

## Dependencies

The file depends on Linux networking headers, POSIX sockets, namespace syscalls, tun/tap ioctls, ethtool ioctls, pthreads, libbpf TC APIs, `bpf_util.h`, `network_helpers.h`, and `test_progs.h`. Optional packet capture depends on libpcap when `TRAFFIC_MONITOR` is defined.

## Integration Points

Many BPF networking prog tests include `network_helpers.h` and link this implementation to set up isolated sockets, namespaces, test packets, and TC hooks. The helpers abstract repetitive environment setup so individual tests can focus on BPF behavior.

## Risks

These helpers interact with host networking state, namespaces, capabilities, `/dev/net/tun`, ethtool support, and optional libpcap availability. Cleanup paths must preserve errno and close fds to prevent test pollution. Shelling out to `ip` and using abstract Unix sockets make behavior dependent on system tooling and namespace permissions.

## Test and Build Signals

Build success depends on Linux networking and libbpf headers, plus libpcap if traffic monitoring is enabled. Runtime signals include successful server/client connection, namespace create/open/restore, tun/tap setup, TC hook attach, expected byte echo in `send_recv_data()`, and clean traffic monitor startup/shutdown without leaked threads or fds.
