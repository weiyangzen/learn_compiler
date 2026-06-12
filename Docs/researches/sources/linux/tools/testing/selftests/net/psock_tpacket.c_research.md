# Research: sources/linux/tools/testing/selftests/net/psock_tpacket.c

## Purpose

`psock_tpacket.c` tests AF_PACKET TPACKET ring behavior for receive and transmit paths. It covers TPACKET_V1 RX/TX rings, TPACKET_V2 RX/TX rings, and TPACKET_V3 RX rings, validating ring setup, mmap layout, status transitions, payload delivery, and block metadata.

## Important APIs/Data Structures

- `struct ring` stores ring descriptors, mmap state, sockaddr_ll binding info, version, ring type, frame length, and request union.
- `struct block_desc` mirrors TPACKET_V3 block headers used by the test.
- `union frame_map` provides typed access to V1/V2 frame layouts.
- `pfsocket()` creates an AF_PACKET socket and sets `PACKET_VERSION`.
- `setup_ring()`, `mmap_ring()`, `bind_ring()`, `walk_ring()`, and `unmap_ring()` manage lifecycle.
- Walkers validate V1/V2 RX, TX, and V3 RX behavior.

## Control Flow

`main()` performs bit-width checks and calls `test_tpacket()` for supported version/type combinations. Each test creates a packet socket, sets up the requested ring, mmaps it, binds it to loopback, executes the version-specific walker, unmaps, and closes. RX walkers generate UDP traffic through `psock_lib.h`, poll packet rings, validate Ethernet/IP payloads, and return ownership to the kernel. TX walkers fill ring frames with generated payloads and request send.

## Dependencies

The program depends on AF_PACKET, `PACKET_RX_RING`, `PACKET_TX_RING`, `TPACKET_V1/V2/V3` ABI definitions, `mmap`, `poll`, loopback, packet filters, and shared UDP payload helpers.

## Integration Points

It directly exercises the packet socket mmap ABI exposed by the kernel. It also integrates with kselftest through `kselftest.h` and with `psock_lib.h` for deterministic traffic generation.

## Risks

TPACKET status bits and alignment requirements are subtle; incorrect structure assumptions can cause false failures. Timing is involved when polling for packets. TX ring behavior differs by version and kernel support; V3 TX is intentionally not a primary covered path. The test assumes loopback captures two packets per UDP send in RX paths.

## Test/Build Signals

Progress dots and packet/byte summaries indicate ring walking. Nonzero exit occurs on socket setup, mmap, payload validation, block-header validation, or packet-count mismatches. Bit-width checks guard against unsupported user/kernel ABI combinations.
