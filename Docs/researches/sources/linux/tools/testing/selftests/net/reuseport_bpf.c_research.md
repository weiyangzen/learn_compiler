# Research: sources/linux/tools/testing/selftests/net/reuseport_bpf.c

## Purpose

`reuseport_bpf.c` tests classic and extended BPF selection programs for `SO_REUSEPORT` groups. It verifies packet dispatch by a modulus over packet data, program replacement, invalid filter combinations, non-reuseport rejection, UDP/TCP behavior, IPv4/IPv6, and IPv4-to-IPv6 mapped delivery.

## Important APIs/Data Structures

- `struct test_params` describes receive family, send family, protocol, socket count, receive port, and source-port base.
- `attach_ebpf()` loads a socket-filter eBPF program through `bpf(BPF_PROG_LOAD)` and attaches it with `SO_ATTACH_REUSEPORT_EBPF`.
- `attach_cbpf()` attaches a classic BPF program with `SO_ATTACH_REUSEPORT_CBPF`.
- `build_recv_group()` creates the reuseport group and optionally enables TCP Fast Open.
- `test_recv_order()` sends encoded words and checks selected socket indexes.
- Constructor/destructor code temporarily raises `RLIMIT_MEMLOCK`.

## Control Flow

`main()` unshares a network namespace, brings loopback up, then runs many test matrices. Each BPF test creates a reuseport group, sends data from controlled source ports, and expects socket `sport % mod`. It then reattaches a program with a smaller modulus and repeats. Extra tests assert two independently filtered sockets cannot join one group, filters cannot attach to non-reuseport sockets, and filters can be attached before bind. TCP tests enable Fast Open so data is available with the connection attempt.

## Dependencies

Dependencies include namespace unshare, `ip link set lo up`, IPv4/IPv6 sockets, `SO_REUSEPORT`, classic BPF, eBPF socket filters, `bpf()` syscall, TCP Fast Open sysctl access, epoll, and sufficient memlock limit.

## Integration Points

The program directly targets reuseport BPF kernel APIs and their socket lookup behavior. It uses kselftest exit helpers through `kselftest.h` and standard process namespace isolation.

## Risks

eBPF loading can fail if memlock or verifier policy differs. TCP Fast Open sysctl writes require privileges. The test uses fixed ports but isolates them in a new namespace. The source contains a duplicated `for` line in `test_recv_order()`; as written, it still compiles and executes the intended fd lookup loop.

## Test/Build Signals

Scenario banners and per-packet `Socket N: value` lines show dispatch. Final success prints `SUCCESS`. Any selected-socket mismatch, failed expected error, or setup failure exits nonzero.
