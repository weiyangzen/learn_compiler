# Research: sources/linux/include/linux/net/intel/libie/rx.h

## Purpose
This header defines Intel Ethernet receive-buffer sizing limits and a packet-type parsing wrapper shared by drivers using libeth RX helpers.

## Important APIs/Data Structures
- `LIBIE_MAX_RX_BUF_LEN` caps a single hardware receive descriptor at 9728 bytes.
- `LIBIE_RX_BUF_LEN(hr)` combines software page/headroom limits with the hardware buffer cap.
- `LIBIE_MAX_RX_FRM_LEN(hr)` caps chained receive frames, allowing up to five descriptors while respecting the 16382-byte hardware frame limit.
- `LIBIE_MAX_MTU` derives the maximum MTU after link-layer overhead.
- `LIBIE_RX_PT_NUM` defines the packet-type lookup table size.
- `libie_rx_pt_lut[]` maps hardware packet type values to `struct libeth_rx_pt`.
- `libie_rx_pt_parse()` bounds-checks a hardware packet type and returns parsed packet metadata.

## Control Flow
Receive paths compute buffer and frame limits from headroom and hardware constants. Packet-type parsing must go through `libie_rx_pt_parse()`, which maps out-of-range hardware values to entry zero before indexing the lookup table.

## Dependencies
The header depends on `<net/libeth/rx.h>` for libeth receive sizing helpers and `struct libeth_rx_pt`.

## Integration Points
It integrates Intel i40e/ice/iavf-style receive descriptors with common libeth packet parsing and buffer management. Drivers use it to size RX buffers and interpret hardware packet type fields.

## Risks
Bypassing the parser and indexing `libie_rx_pt_lut` directly can read out of bounds. MTU and buffer calculations depend on correct headroom values. Hardware frames above the derived maximum require segmentation/drop handling by the driver.

## Test/Build Signals
Build signals include drivers referencing libie RX helpers. Runtime tests should cover maximum MTU validation, receive of large chained frames, invalid packet type fallback to entry zero, and expected parsing for common IPv4/IPv6/TCP/UDP packet types.
