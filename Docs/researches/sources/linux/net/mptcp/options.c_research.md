# Research: sources/linux/net/mptcp/options.c

## Purpose

`options.c` is the MPTCP TCP-option parser, option selector, inbound option processor, checksum helper, receive-window coordinator, and option serializer. It implements the wire-format logic for MP_CAPABLE, MP_JOIN, DSS, ADD_ADDR, RM_ADDR, MP_PRIO, MP_FASTCLOSE, MP_FAIL, and MP_RST.

## Important APIs/Data Structures

- `mptcp_get_options()` scans TCP options and fills `struct mptcp_options_received`.
- `mptcp_syn_options()`, `mptcp_synack_options()`, and `mptcp_established_options()` decide which outbound MPTCP options to reserve.
- `mptcp_incoming_options()` applies received options to MPTCP socket/subflow state and skb extensions.
- `mptcp_write_options()` serializes `struct mptcp_out_options` into TCP option bytes.
- `__mptcp_expand_seq()` expands 32-bit DSN/ACK fields relative to known 64-bit sequence state.
- `__mptcp_make_csum()` and `mptcp_make_csum()` compute DSS pseudo-header checksums.
- `mptcp_update_rcv_data_fin()` records DATA_FIN sequence state.
- `mptcp_get_reset_option()` exports a serialized MP_RST option for skb reset metadata.

## Control Flow

Parsing starts in `mptcp_get_options()`, which walks TCP options safely and delegates MPTCP suboptions to `mptcp_parse_option()`. Each subtype performs strict length checks, validates flags/version where required, copies keys/tokens/nonces/HMACs/addresses/mapping fields, and records selected suboption bits.

Outbound option selection is split by TCP phase. SYN and SYN/ACK helpers emit MP_CAPABLE or MP_JOIN handshake options from subflow/request state. Established option selection prioritizes fallback, RST-carried FASTCLOSE/FAIL/RST, third-ACK MP_CAPABLE/MP_JOIN, DSS mappings/ACKs/DATA_FIN, path-manager ADD_ADDR/RM_ADDR, and MP_PRIO while tracking remaining TCP option space.

Inbound established processing first handles fallback, parses options, verifies the subflow reaches fully established state, applies non-DSS control options to PM and subflow state, updates MPTCP ACK/window state from DSS ACKs, records DATA_FIN on zero-length packets, and attaches `SKB_EXT_MPTCP` mapping metadata for payload packets.

Serialization writes mutually exclusive option groups in priority order: DSS, MP_CAPABLE, MP_JOIN, ADD_ADDR, FASTCLOSE, MP_FAIL, MP_RST, or fallback. It may append compatible MP_PRIO or RM_ADDR and then synchronizes the TCP receive window with the MPTCP-level receive window.

## Dependencies

The file depends on TCP option layout, `protocol.h` structures, MPTCP MIB counters, SHA-256/HMAC helpers, skb extensions, tracepoints, TCP receive-window scaling, path-manager APIs from `pm.c`, and socket/subflow state helpers from the wider MPTCP implementation.

## Integration Points

Subflow connect/listen paths call SYN/SYNACK helpers. TCP output calls `mptcp_established_options()` and `mptcp_write_options()`. TCP input calls `mptcp_incoming_options()` after ACK processing. Path management integrates through ADD_ADDR/RM_ADDR/MP_PRIO/MP_FAIL callbacks. Crypto integrates through MP_CAPABLE IDSN derivation and ADD_ADDR HMAC validation. MIB counters expose option events and errors.

## Risks

TCP option space is tight and many MPTCP suboptions are mutually exclusive; incorrect size accounting can drop required protocol state. Endianness and 32-to-64-bit sequence expansion are protocol-critical. ADD_ADDR HMAC validation must use peer/local keys in the correct order. Fully established checks must distinguish MP_CAPABLE fallback from MP_JOIN reset behavior. Receive-window sharing uses atomic state and can conflict across subflows. Checksum negotiation intentionally parses mismatched checksums so later paths can reset per RFC behavior.

## Test/Build Signals

Build with MPTCP, optional IPv6, and checksum support selected by Kconfig. Runtime signals include successful MP_CAPABLE and MP_JOIN handshakes, DSS ACK/map processing, DATA_FIN handling, ADD_ADDR HMAC acceptance/rejection, RM_ADDR and MP_PRIO behavior, FASTCLOSE/FAIL/RST transmission and receipt, checksum-required interoperability, MIB counter movement, and packet captures matching RFC 8684 option encodings.
