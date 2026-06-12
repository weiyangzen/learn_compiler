# Research: sources/linux/tools/testing/selftests/net/reuseport_bpf_cpu.c

## Purpose

`reuseport_bpf_cpu.c` tests classic BPF reuseport selection using the receive CPU ID. It creates one reuseport socket per online CPU and verifies loopback packets sent while pinned to a CPU arrive on the socket with the same index.

## Important APIs/Data Structures

- `PORT` is fixed at 8888.
- `build_rcv_group()` creates UDP or TCP reuseport sockets for a family.
- `attach_bpf()` attaches a classic BPF program that returns `SKF_AD_OFF + SKF_AD_CPU`.
- `send_from_cpu()` pins the process with `sched_setaffinity()`, connects, and sends one byte.
- `receive_on_cpu()` maps the ready epoll fd back to a socket index and compares it with the CPU ID.

## Control Flow

`main()` unshares a network namespace, brings loopback up, counts online CPUs, allocates fd storage, and runs `test()` for IPv4 UDP, IPv6 UDP, IPv4 TCP, and IPv6 TCP. Each `test()` builds the group, attaches the CPU BPF program, registers fds with epoll, sends in forward, reverse, even, and odd CPU orders, verifies each receive, then closes fds.

## Dependencies

It depends on CPU affinity support, loopback delivery remaining on the sending CPU, network namespace unshare, `SO_REUSEPORT`, classic BPF ancillary data, epoll, IPv4/IPv6, TCP, and UDP.

## Integration Points

The test targets kernel reuseport BPF CPU selection and packet receive CPU accounting. It isolates fixed-port sockets inside a private netns.

## Risks

The key assumption is loopback receive CPU equals the pinned sender CPU. Scheduler, CPU hotplug, cpuset restrictions, or virtualized environments can invalidate that assumption. The number of sockets scales with online CPUs, which can be large.

## Test/Build Signals

Each receive prints `send cpu X, receive socket Y`. Success ends with `SUCCESS`; a mismatch exits nonzero with `cpu id/receive socket mismatch`.
