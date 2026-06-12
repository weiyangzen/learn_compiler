# Research: sources/linux/include/scsi/fc_frame.h

## Purpose
`fc_frame.h` defines the libfc `fc_frame` wrapper around `sk_buff`, metadata stored in `skb->cb`, allocation/free helpers, FC header/payload accessors, 24-bit address conversion helpers, CRC checking, and FC header fill routines.

## Important APIs/Data Structures
`struct fc_frame` embeds an `sk_buff`. `struct fcoe_rcv_info` stores per-frame metadata: local port, sequence, FCP packet, CRC, max payload, SOF/EOF, flags, encapsulation info, and granted MAC. Macros such as `fp_skb()`, `fr_hdr()`, `fr_len()`, `fr_dev()`, `fr_seq()`, `fr_sof()`, and `fr_eof()` access skb data and control-block metadata.

Important helpers include `ntoh24()`, `hton24()`, `fc_frame_init()`, `fcoe_dev_from_skb()`, `fc_frame_alloc()`, `fc_frame_free()`, `fc_frame_is_linear()`, `fc_frame_header_get()`, `fc_frame_sid()`, `fc_frame_did()`, `fc_frame_payload_get()`, `fc_frame_payload_op()`, `fc_frame_class()`, `fc_frame_crc_check()`, `fc_frame_rctl()`, `fc_frame_is_cmd()`, `fc_frame_leak_check()`, `__fc_fill_fc_hdr()`, and `fc_fill_fc_hdr()`.

## Control Flow
Transport code allocates frames with FC/FCoE headroom and tailroom, initializes frame metadata, fills FC headers and payloads, sends them through libfc or low-level drivers, and frees the skb when done. Receive paths import an skb, use the control block as `fcoe_rcv_info`, validate lengths before reading payloads, derive source/destination FC IDs, and dispatch based on R_CTL, type, or payload opcode.

## Dependencies
The header depends on Linux scatterlist/skbuff support, SCSI command types, FC FS definitions, FCP definitions, encapsulation helpers, and Ethernet address constants.

## Integration Points
`libfc.h` uses `fc_frame` throughout local-port receive, exchange manager, ELS/CT, discovery, remote-port, and FCP layers. FCoE low-level drivers use the headroom/tailroom and `fcoe_rcv_info` metadata to bridge Ethernet frames into libfc.

## Risks
The `skb->cb` area must be large enough for `fcoe_rcv_info`; the header enforces this with `BUILD_BUG_ON()` in `fcoe_dev_from_skb()`. Payload accessors only check minimum length, so callers must know exact payload layouts. 24-bit FC IDs need explicit conversion, and non-linear skbs may not be safe for all payload access patterns.

## Test/Build Signals
Build signals include frame users compiling against `skb->cb` size and FC header types. Runtime signals include correct SID/DID extraction, payload length rejection, CRC validation, frame leak checks, and successful frame transmission/reception through libfc and FCoE paths.
