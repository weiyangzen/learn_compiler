# Research: sources/linux/net/nfc/digital_dep.c

## Purpose
`digital_dep.c` implements NFC-DEP activation and data exchange for the NFC Digital stack, including ATR/PSL negotiation, DEP request/response PDUs, chaining, ACK/NACK/ATN/RTOX supervision, initiator flow, and target-mode flow.

## Important APIs/data structures
- Packed PDU structures include `digital_atr_req`, `digital_atr_res`, `digital_psl_req`, `digital_psl_res`, and `digital_dep_req_res`.
- Payload-size and response-wait-time tables map protocol bit fields to payload limits and command timeouts.
- `digital_in_send_atr_req()` starts initiator activation; `digital_in_recv_atr_res()` handles ATR_RES; `digital_in_send_psl_req()` optionally switches to 424F.
- `digital_in_send_dep_req()` sends initiator DEP_REQ data; `digital_in_recv_dep_res()` handles DEP_RES data, ACK/NACK, ATN, and RTOX.
- `digital_tg_recv_atr_req()` handles target-mode activation; `digital_tg_send_atr_res()` answers; `digital_tg_recv_dep_req()` receives target-mode DEP_REQ; `digital_tg_send_dep_res()` sends DEP_RES.
- `digital_send_dep_data_prep()` and `digital_recv_dep_data_gather()` split and reassemble chained payloads.

## Control flow
Initiator activation constructs ATR_REQ with NFCID3, payload capability, and optional general bytes, wraps start-of-data and CRC, then waits for ATR_RES. The response establishes remote payload size, response wait timeout, and remote general bytes. If Felica/424F is supported, PSL can change RF technology and framing before reporting the DEP link up to the NFC core.

Initiator data exchange prepends a DEP_REQ header, fragments payloads larger than the remote maximum, saves transmitted PDUs for retry, and sends through the digital command queue. Responses are parsed by PFB type: I-PDUs advance packet number and gather chained data, ACKs continue chained transmit, NACKs/CRC failures can retry, ATN resends saved data, and RTOX extends timeout handling.

Target mode listens for ATR_REQ, validates DID and general bytes, configures RF/CRC, sends ATR_RES, then routes following frames to PSL or DEP handlers. Received target DEP_REQ PDUs are validated for DID/NAD/PNI, chained data is gathered and delivered through `nfc_tm_data_received()`, and outgoing target responses use saved skb state for ACK/NACK/ATN recovery.

## Dependencies
This file depends on `digital_core.c` command queue, RF/framing configuration, skb allocation, CRC hooks, and NFC core DEP/LLCP APIs such as `nfc_dep_link_is_up()`, `nfc_tm_data_received()`, `nfc_get_local_general_bytes()`, and `nfc_set_remote_general_bytes()`.

## Integration points
Initiator DEP link-up is called from `digital_core.c`'s NFC core `dep_link_up` operation. Initiator data exchange is selected when `curr_protocol == NFC_PROTO_NFC_DEP`. Target-mode activation is reached from digital target listen callbacks, and target data is delivered into NFC core target-mode/LLCP paths.

## Risks
The DEP state machine is sensitive to packet number increments, saved skb lifetime, chained skb ownership, DID/NAD validation, and retry counters. Error paths must call upper callbacks exactly once and free chained/saved buffers. Timeout and RTOX behavior must not permit unbounded retries or stale state after link loss. RF technology switching through PSL must synchronize CRC handlers and hardware framing.

## Test/build signals
Runtime signals include successful ATR_REQ/ATR_RES activation, optional PSL to 424F, general-byte propagation, payload-size negotiation, initiator and target DEP data exchange, chained payload send/receive, ACK continuation, NACK/ATN retry behavior, RTOX handling, and clean link-down clearing `curr_protocol`, saved skb, and chaining skb.
