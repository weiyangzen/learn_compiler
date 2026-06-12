# Research: sources/linux/net/nfc/llcp_commands.c

## Purpose

`llcp_commands.c` builds and parses LLCP TLVs and constructs outbound LLCP PDUs. It covers general bytes parsing, connection parameter parsing, service discovery TLVs, connection management PDUs, supervisory PDUs, numbered I frames, and unnumbered UI frames.

## Important APIs and Data Structures

- TLV APIs: `nfc_llcp_build_tlv()`, `nfc_llcp_build_sdres_tlv()`, `nfc_llcp_build_sdreq_tlv()`, `nfc_llcp_free_sdp_tlv()`, `nfc_llcp_free_sdp_tlv_list()`, `nfc_llcp_parse_gb_tlv()`, and `nfc_llcp_parse_connection_tlv()`.
- PDU send APIs: `nfc_llcp_send_symm()`, `nfc_llcp_send_connect()`, `nfc_llcp_send_cc()`, `nfc_llcp_send_snl_sdres()`, `nfc_llcp_send_snl_sdreq()`, `nfc_llcp_send_dm()`, `nfc_llcp_send_disconnect()`, `nfc_llcp_send_i_frame()`, `nfc_llcp_send_ui_frame()`, and `nfc_llcp_send_rr()`.
- Internal helpers `llcp_add_header()`, `llcp_add_tlv()`, `llcp_allocate_pdu()`, and `nfc_llcp_allocate_snl()` centralize sk_buff/PDU construction.

## Control Flow

TLV parsers iterate over type/length/value arrays and update either local remote-link parameters or socket remote parameters. PDU builders allocate sk_buffs with NFC headroom, prepend the two-byte LLCP header, append TLVs or payload data, and enqueue frames on either `local->tx_queue` or a socket queue. I-frame and UI-frame send paths copy user message data, fragment it by remote MIU, and enqueue one PDU per fragment.

Service discovery requests move TLVs into `local->pending_sdreqs` under `sdreq_lock` and arm the SDP timer if needed. DM and RR frames are queued at the head of the local transmit queue so control responses are prioritized.

## Dependencies

The file depends on `llcp.h`, local `nfc.h`, NFC data exchange APIs, sk_buff allocation helpers, socket/message copy helpers, endian helpers, timers, and local LLCP SAP/queue functions from `llcp_core.c`.

## Integration Points

Socket operations call these send helpers for connect, disconnect, data, and datagram paths. LLCP core calls TLV parsers during link setup and connection handling, and uses `nfc_llcp_recv()` as the callback for `nfc_data_exchange()`.

## Risks

TLV parsing advances by advertised lengths without strong bounds validation inside each case, so malformed remote TLVs are a protocol-risk area. `llcp_add_tlv()` has an explicit missing length-check note. I-frame flow control depends on socket queue lengths and remote RW state. Message copying allocates full user payloads before fragmentation, which can be memory-heavy for large sends.

## Test and Build Signals

Signals include correct TLV encoding lengths for fixed and variable TLVs, valid general bytes negotiation, CONNECT/CC parameter exchange, SDP request/response timeout behavior, I/UI fragmentation by MIU, RR sequence byte generation, and successful `nfc_data_exchange()` callbacks after SYMM and queued PDUs.
