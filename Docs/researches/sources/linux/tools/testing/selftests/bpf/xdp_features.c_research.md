# Research: sources/linux/tools/testing/selftests/bpf/xdp_features.c

## Purpose
This userspace test checks whether advertised netdev XDP feature flags match behavior detected by actual packet flow. It can run as a device under test (DUT) or as a tester peer, coordinating over TCP control messages and UDP echo packets while attaching BPF skeleton programs.

## Important APIs/data structures
- `struct env` stores interface identity, tester/DUT mode, selected `netdev_xdp_act` feature, XDP action, and control/data socket addresses.
- Uses `xdp_features.skel.h` programs and maps including DUT stats, tester stats, CPU map, and devmap.
- Uses `struct tlv_hdr` and `enum test_commands` from `xdp_features.h` for control protocol messages.
- Uses libbpf attach/query APIs: `bpf_xdp_attach`, `bpf_xdp_detach`, `bpf_xdp_query`, map lookup/update, skeleton open/load/attach/destroy.

## Control flow
`main` parses arguments, opens and loads the skeleton, stores peer addresses in rodata, and then runs either `dut_run` or `tester_run`. The DUT accepts a TCP control connection, handles start/stop/query/stat commands, attaches the selected XDP program, and runs a UDP echo thread. The tester queries advertised capabilities, attaches a checker program, starts the DUT, sends UDP echo traffic, reads DUT stats, stops the DUT, and prints detected versus advertised status.

## Dependencies
The file depends on libbpf, generated skeletons, `network_helpers`, IPv6 or IPv4-mapped-IPv6 sockets, driver-mode XDP support, and netdev feature reporting via `bpf_xdp_query`.

## Integration points
It integrates userspace orchestration with BPF programs generated from the companion skeleton source. It is intended for two-endpoint or loopback-style XDP feature validation where one side observes packets while the other side exercises XDP actions.

## Risks
- The DUT echo thread setup assigns to the local `sockfd` parameter rather than the caller's `echo_sockfd`, so ownership/error-path assumptions need care.
- Driver-mode XDP and selected actions may be hardware or driver dependent.
- The control protocol has minimal framing and fixed buffer sizes, so malformed or partial messages are treated as simple errors.
- Stats interpretation differs by action and can be misleading if packets are lost for non-XDP reasons.

## Test/build signals
Build signal is successful compilation with the generated `xdp_features` skeleton and network helpers. Runtime signal is tester output showing each feature as detected/not detected and advertised/not advertised, with clean XDP detach on stop or exit.
