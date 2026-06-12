# Research: sources/linux/tools/testing/selftests/net/tap.c

## Purpose

`tap.c` is a kselftest harness for macvtap/TAP packet validation. It creates a dummy lower device and a macvtap device, opens the corresponding `/dev/tapN`, sends valid virtio-net-header packets, and verifies that a malformed GSO packet with an invalid Ethernet protocol is rejected instead of triggering a kernel crash.

## Important APIs and Data Structures

Netlink helpers include `rtattr_add`, `rtattr_begin`, `rtattr_end`, `rtattr_add_str`, `rtattr_add_any`, `dev_create`, `dev_delete`, and `macvtap_fill_rtattr`. TAP setup uses `opentap`, `if_nametoindex`, `/dev/tap%d`, and `TUNSETIFF` with `IFF_TAP | IFF_NO_PI | IFF_VNET_HDR | IFF_MULTI_QUEUE`.

Packet builders include `build_eth`, `add_csum`, `finish_ip_csum`, `build_ip_csum`, `build_ipv4_header`, `build_udp_packet`, `build_test_packet_valid_udp_gso`, `build_test_packet_valid_udp_csum`, and `build_test_packet_crash_tap_invalid_eth_proto`. The fixture `tap` stores the opened TAP fd and the `TEST_F` cases write generated packets to it.

## Control Flow

Fixture setup creates `xdummy0`, creates `xmacvtap0` linked to the dummy with a fixed source MAC, and opens the tap file descriptor. Each test zeroes a packet buffer, builds one packet flavor, writes it to the TAP fd, and asserts the expected return. The valid UDP GSO and valid UDP checksum packets must write successfully; the invalid Ethernet protocol GSO packet must fail with `-1` and `EINVAL`. Fixture teardown closes the fd and deletes both netdevs.

## Dependencies

The file depends on kselftest harness macros, netlink route APIs, `/dev/tapN` device nodes, `linux/if_tun.h`, `linux/virtio_net.h`, Ethernet/IP/UDP header definitions, and privilege/capabilities sufficient to create dummy and macvtap devices.

## Integration Points

It integrates with kernel rtnetlink link creation, macvtap device setup, the tun/tap ioctl path, virtio-net header parsing, UDP GSO validation, and the kselftest C harness result machinery.

## Risks

The test assumes predictable `/dev/tap%d` naming from the macvtap ifindex. Netlink requests do not read detailed ACK payloads, so some setup failures are reported only as send/status mismatches. Packet builders manually compute checksums and offsets; mistakes there could turn a kernel validation regression into a test construction failure.

## Test and Build Signals

Build success requires compiling with the kselftest harness include path and Linux UAPI headers. Runtime signals are three kselftest cases: two successful writes for valid packets and one `EINVAL` rejection for the invalid GSO/ethertype packet, followed by successful teardown.
