# Research: sources/linux/tools/testing/selftests/net/tun.c

## Purpose
`tun.c` is a kselftest harness for TAP/TUN queue lifetime behavior and virtio-net UDP tunnel GSO/GRO behavior through Geneve. It checks both simple queue detach/delete ordering and end-to-end segmented UDP tunnel packets across TAP devices with vnet tunnel headers.

## Important APIs/Data Structures
The file uses `kselftest_harness.h` fixtures (`FIXTURE`, `TEST_F`, `FIXTURE_VARIANT_ADD`, `XFAIL_ADD`, `TEST_HARNESS_MAIN`) and helper APIs from `tuntap_helpers.h`. Key data structures include `geneve_setup_config`, `virtio_net_hdr_v1_hash_tunnel`, `FIXTURE_DATA(tun)`, and `FIXTURE_VARIANT(tun_vnet_udptnl)`. Constants define Geneve tunnel type combinations (`UDP_TUNNEL_GENEVE_4IN4`, `6IN4`, `4IN6`, `6IN6`), header lengths, maximum packet sizes, and expected GSO segment counts.

## Control Flow
The simple `tun` fixture allocates two TAP queues and runs five lifecycle tests for delete, detach, close, and reattach ordering. The `tun_vnet_udptnl` fixture opens a TAP/TUN vnet device with tunnel/offload features, configures addresses/neighbors/routes with YNL helpers, creates a Geneve device, and opens a connected UDP socket. Variant generation expands four outer/inner IP-family combinations across size and GSO cases. `send_gso_packet` writes a constructed vnet/Geneve packet into the TAP fd and verifies data received from the UDP tunnel socket. `recv_gso_packet` sends UDP GSO into the tunnel and verifies data and vnet GSO metadata read from TAP.

## Dependencies
Requires `/dev/net/tun`, root privileges, TAP/TUN, Geneve, virtio-net header support, UDP tunnel GSO features (`TUN_F_UDP_TUNNEL_GSO`, `TUN_F_USO4`, `TUN_F_USO6`), YNL-generated rtnetlink bindings, and kernel networking headers.

## Integration Points
The test depends directly on `tuntap_helpers.h` and the YNL build path for generated `rt-*` user headers. It is part of selftests/net C test programs and uses kselftest harness result reporting.

## Risks
The test is feature-rich and sensitive to kernel support for tunnel offloads, route convergence, Geneve device behavior, and virtio header ABI details. Several oversized or invalid-GSO variants are marked `XFAIL_ADD`, so test harness support for expected failures matters. Packet builders must preserve header order and address inversion assumptions.

## Test/Build Signals
Successful execution reports kselftest fixture results from `TEST_HARNESS_MAIN`. Build failures usually indicate missing YNL generated headers/library, missing kernel UAPI definitions, or missing tuntap helper dependencies.
