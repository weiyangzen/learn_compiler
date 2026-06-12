# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb3/t3_cpl.h

## Purpose

`t3_cpl.h` defines the Chelsio Protocol Layer message ABI used between host driver, firmware, and T3 hardware. It enumerates CPL opcodes and status/error codes, describes packed work request and CPL message layouts, and provides bitfield macros for connection setup, Tx/Rx data, RSS, offload, iSCSI/DDP, L2 table, route, RDMA, and ULP memory operations.

## Important APIs and data structures

- `enum CPL_opcode` names hardware/firmware messages such as passive/active open, close, abort, Tx/Rx data, Tx packet, trace packet, L2 table operations, route operations, barrier, RDMA, and async notifications.
- `enum CPL_error` and adjacent small enums define CPL status/error values, connection policy values, TCP option mode values, TX packet LSO Ethernet types, congestion-control flavors, and RSS hash types.
- `union opcode_tid`, `MK_OPCODE_TID()`, `OPCODE_TID()`, and `GET_TID()` encode/decode the common opcode/TID word.
- Common headers include `struct tcp_options`, `struct rss_header`, and `struct work_request_hdr`.
- Connection-management structures include passive open, active open, establish, accept reply, TCB get/set, close, abort, and peer close messages.
- Data-path structures include `struct tx_data_wr`, `struct cpl_tx_data`, `struct cpl_tx_data_ack`, `struct cpl_wr_ack`, `struct cpl_rx_data`, `struct cpl_rx_data_ack`, and DDP-related receive structures.
- NIC packet structures include `struct cpl_tx_pkt`, `struct cpl_tx_pkt_lso`, `struct cpl_trace_pkt`, and `struct cpl_rx_pkt`.
- Table-management structures cover L2T, SMT, and route read/write/delete requests and replies.
- ULP structures include `struct ulp_mem_io` and command macros for ULP memory read/write and ULP Tx packets.

## Control flow

The header has no executable control flow, but it defines the message formats that drive runtime control flow in `sge.c`. Tx code fills `struct cpl_tx_pkt` or `struct cpl_tx_pkt_lso` before ringing hardware. Rx code inspects `struct rss_header.opcode` to decide whether a response is Ethernet (`CPL_RX_PKT`), trace data, async notification, or offload traffic. Offload clients use the connection and data CPL structures to build SKBs that the SGE sends as work requests.

## Dependencies

The file uses Linux fixed-width and endian types such as `u8`, `__be16`, `__be32`, and `__be64`, expected to be available through including translation units. It does not include local headers directly in the viewed content, but its layouts are consumed by `sge.c` and other cxgb3 offload code. The fields and opcodes are coupled to firmware and hardware protocol definitions.

## Integration points

- `sge.c` uses `struct cpl_tx_pkt`, `struct cpl_tx_pkt_lso`, `struct cpl_rx_pkt`, `struct rss_header`, `struct work_request_hdr`, `CPL_RX_PKT`, `CPL_TRACE_PKT`, `CPL_ASYNC_NOTIF`, `CPL_TX_PKT`, and `CPL_TX_PKT_LSO`.
- Firmware work requests use `work_request_hdr` fields plus `WR_*` macros for length, TID, generation, SOP/EOP, completion, and opcode.
- Offload clients communicate through SKBs containing these CPL structures; `t3_offload_tx()` assumes work request headers are already populated for offload traffic.
- RSS metadata macros such as `G_HASHTYPE()` allow receive paths to identify 4-tuple TCP hashes and select GRO/LRO behavior.

## Risks

- This header defines wire-format structures. Padding, type width, endian conversion, or field-order mistakes can break the ABI with hardware/firmware.
- Many `V_*` macros do not mask input before shifting, so callers must provide bounded values.
- Some structures are interpreted directly from packet data or descriptor immediate data. Misaligned assumptions or missing byte-order conversion can lead to incorrect TID, length, VLAN, checksum, or opcode interpretation.
- Because the header covers many offload protocols, small changes can affect Ethernet, TCP offload, RDMA, iSCSI/DDP, and management paths simultaneously.

## Test and build signals

- Build signals include successful compilation of SGE Tx/Rx code and offload clients using the CPL structures.
- Static signals should focus on endian annotations, direct casts from SKB data to CPL structs, and structure-size assumptions used in descriptor length calculations.
- Runtime signals include correct Tx packet construction, receive opcode classification, RSS hash behavior, VLAN/checksum extraction, LSO work requests, and offload connection message handling.
