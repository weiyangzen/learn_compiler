# Research: sources/linux/drivers/hid/intel-ish-hid/ishtp/loader.h

## Purpose
Defines the ISHTP firmware-loader fixed-client protocol, DMA fragment descriptor format, loader timeouts/retry limits, capability/address constants, and firmware manifest structures.

## Important APIs/data structures
Defines loader command IDs, `LOADER_XFER_MODE_DMA`, `union loader_msg_header`, query/query-ack, fragment/fragment-ack, `struct fragment_dscrpt`, flexible `struct loader_xfer_dma_fragment`, start/start-ack, and `union loader_recv_message`. Also defines `ISHTP_SUPPORT_CAP_LOADER`, `ISHTP_LOADER_CLIENT_ADDR`, `ISHTP_LOADER_TIMEOUT`, `ISHTP_LOADER_RETRY_TIMES`, manifest alignment/signature, version structures, and `struct ish_global_manifest`.

## Control flow
The protocol sequence represented here is transfer query, DMA fragment table transfer, and start. Header bits distinguish requests from responses, command IDs, continuation, and status. Manifest definitions support post-load version extraction.

## Dependencies
Includes Linux bits, jiffies, sizes, types, and `ishtp-dev.h` for IPC payload sizing. Uses fixed-width little-endian types for firmware ABI compatibility.

## Integration points
Consumed by `loader.c` and by HBM capability detection in `hbm.c`. The fixed client address must match `recv_fixed_cl_msg()` routing.

## Risks
`FRAGMENT_MAX_NUM` is derived from available IPC payload size and the flexible struct header; any protocol size change affects maximum fragment table entries. Packed bitfield interpretation in `loader_msg_header` must match firmware. Timeout/retry constants are policy embedded in the ABI helper.

## Test/build signals
Compilation checks protocol structure references. Runtime loader success validates command layouts, fragment count sizing, response parsing, and manifest interpretation.
