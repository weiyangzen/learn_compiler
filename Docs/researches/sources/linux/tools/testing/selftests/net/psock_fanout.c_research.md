# Research: sources/linux/tools/testing/selftests/net/psock_fanout.c

## Purpose

`psock_fanout.c` tests packet socket fanout control and datapath behavior. It validates invalid fanout combinations, group membership constraints, max-member accounting, unique group IDs, and delivery distribution for hash, load-balance, CPU, rollover, classic BPF, and eBPF fanout modes.

## Important APIs/Data Structures

- `cfg_max_num_members` switches between legacy integer `PACKET_FANOUT` arguments and `struct fanout_args`.
- `sock_fanout_open()` creates a raw packet socket on loopback, attaches a payload filter, binds it, and joins a fanout group.
- `sock_fanout_set_cbpf()` and `sock_fanout_set_ebpf()` configure fanout selection programs through `PACKET_FANOUT_DATA`.
- RX ring helpers configure `TPACKET_V2` rings and count ready frames.
- Control tests include `test_unbound_fanout()`, `test_control_single()`, `test_control_group()`, `test_control_group_max_num_members()`, and `test_unique_fanout_group_ids()`.
- `test_datapath()` drives UDP traffic and checks expected packet counts.

## Control Flow

`main()` optionally parses max-member mode, ensures loopback is up, runs control tests, then runs datapath tests across supported fanout types. For datapath tests, two fanout sockets are opened in one group, packet rings are mapped, optional BPF fanout data is attached, UDP packets are sent via helpers from `psock_lib.h`, and the ring counts are compared against expected distribution. CPU fanout pins the process when needed.

## Dependencies

The program depends on AF_PACKET sockets, loopback, `linux/if_packet.h`, `mmap` packet rings, classic BPF, the `bpf()` syscall for eBPF, scheduler affinity APIs, and shared payload helpers in `psock_lib.h`.

## Integration Points

It exercises kernel packet socket fanout setup via `setsockopt(SOL_PACKET, PACKET_FANOUT)` and fanout selector attachment via `PACKET_FANOUT_DATA`. It also integrates with kselftest output through `kselftest.h`.

## Risks

Packet counts can vary if loopback state, filtering, or ring sizing changes. eBPF verifier failures abort the test and print verifier logs. CPU fanout depends on affinity and loopback delivery running on the expected CPU. Group-ID uniqueness tests can be sensitive to concurrent packet fanout users.

## Test/Build Signals

The program prints informational count lines and exits nonzero on unexpected setup success/failure or datapath distribution mismatch. Successful execution covers both control-plane validation and actual packet delivery over fanout rings.
