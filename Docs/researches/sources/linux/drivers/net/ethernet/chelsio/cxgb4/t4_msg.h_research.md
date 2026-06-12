# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/t4_msg.h

## Purpose

`t4_msg.h` defines the Chelsio Protocol Layer command and response ABI used between host driver, adapter firmware, and hardware offload engines. It maps CPL opcodes, errors, wire-format message structures, work request headers, and field packing macros for connection management, TCB access, packet transmit/receive, firmware payloads, ULP memory operations, iSCSI, RDMA-related messages, tunnel LSO, and TLS/security offload.

## Important APIs/Data Structures

- The first opcode enum assigns command ids such as `CPL_PASS_OPEN_REQ`, `CPL_ACT_OPEN_REQ`, `CPL_SET_TCB_FIELD`, `CPL_TX_PKT`, `CPL_RX_PKT`, `CPL_FW4_MSG`, `CPL_FW6_MSG`, `CPL_TX_TNL_LSO`, `CPL_TX_SEC_PDU`, `CPL_TLS_DATA`, and `CPL_RX_TLS_CMP`.
- `enum CPL_error` names firmware/hardware status values for TCAM misses, bad routes, connection resets, timeouts, abort failures, and embedded RDMA replies.
- ULP and offload mode constants include `ULP_MODE_ISCSI`, `ULP_MODE_RDMA`, `ULP_MODE_TCPDDP`, `ULP_MODE_FCOE`, and `ULP_MODE_TLS`.
- `union opcode_tid` is the common first word for many CPL messages: high bits carry opcode and low 24 bits carry a TID. `MK_OPCODE_TID()`, `GET_TID()`, `CPL_OPCODE_G()`, and related macros form and parse it.
- `struct rss_header` describes RSS metadata prepended to selected receive messages, including channel, filter hit, hash type, IPv6 flag, queue id, and hash value.
- `struct work_request_hdr` and `WR_HDR` are embedded by host-originated work requests.
- Connection lifecycle structures cover passive and active open (`cpl_pass_open_req`, `cpl_pass_accept_req`, `cpl_act_open_req*`), establish replies, close requests/replies, list-server close, abort request/reply, peer close, and TID release.
- TCB access structures include `cpl_get_tcb`, `cpl_get_tcb_rpl`, `cpl_set_tcb_field`, `cpl_set_tcb_field_core`, and `cpl_set_tcb_rpl`.
- Packet structures include `cpl_tx_pkt_core`, `cpl_tx_pkt`, `cpl_tx_pkt_lso_core`, `cpl_tx_pkt_lso`, `cpl_tx_data`, `cpl_rx_data`, `cpl_rx_data_ack`, and `cpl_rx_pkt`.
- Table update structures include L2T and SMT writes, plus SRQ table request/reply layouts.
- Firmware payload structures include `cpl_fw4_pld`, `cpl_fw6_pld`, `cpl_fw4_msg`, `cpl_fw6_msg`, `cpl_fw4_ack`, and `cpl_fw6_msg_ofld_connection_wr_rpl`.
- ULP/TLS/security structures include scatter-gather helpers, memory I/O headers, `cpl_tx_tnl_lso`, `cpl_tx_sec_pdu`, `cpl_tx_tls_sfo`, `cpl_tls_data`, and `cpl_rx_tls_cmp`.

## Control Flow

This header has no executable control flow, but it defines the message-level state transitions used by the driver. Typical flows are:

1. A host work request embeds `work_request_hdr`, a CPL opcode/TID word, and message-specific options.
2. Firmware or hardware returns a CPL response with status fields and the same TID/ATID/STID context.
3. Receive paths decode `rss_header`, opcode, TID, length, VLAN, header-length, and error-vector fields to dispatch packet or offload completions.
4. Offload paths use open/establish/close/abort messages to manage hardware TCP state and use get/set TCB messages for direct connection-state updates.
5. ULP paths chain CPL headers, ULP TX commands, scatter-gather lists, or security command fields to describe iSCSI, TLS, RDMA, and tunnel segmentation operations.

## Dependencies

The header includes `<linux/types.h>` and relies on Linux endian-qualified types and byte-order helpers used by macros, especially `be32_to_cpu()` in `GET_TID()`. Bitfield layouts depend on `__LITTLE_ENDIAN_BITFIELD` to define wire-compatible sub-byte fields in `rss_header`, `tcp_options`, `cpl_rx_data`, `cpl_rx_pkt`, and trace packet structures.

## Integration Points

`t4_msg.h` is the primary shared contract between cxgb4 host-side code and the adapter's CPL interface. It integrates with `t4_tcb.h` for set/get TCB field operations, `t4_values.h` for named values that populate option fields, and `t4_hw.h`/`t4_regs.h` for queue, response, and register-level hardware setup. Tx paths build `cpl_tx_pkt`, `cpl_tx_data`, LSO, tunnel LSO, and TLS messages. Rx paths parse `cpl_rx_pkt`, `cpl_rx_data`, TLS/iSCSI completions, firmware replies, and SGE egress updates.

## Risks

- This file is an ABI definition. Field size, order, endianness type, or bit position changes can make the driver incompatible with firmware or hardware.
- Several messages have T5/T6-specific variants or different field encodings. Choosing the wrong structure for a chip generation can corrupt option fields.
- Bitfield structures are compiler- and endian-sensitive; they are guarded by Linux bitfield macros but still require the intended kernel build environment.
- Some macros use generic names and some fields overlap by design, so caller context must determine whether a word holds a length, queue id, TID, status, or option field.
- Security/TLS offset fields use tightly packed byte ranges. Incorrect start/stop offsets may authenticate or encrypt the wrong bytes.
- The header contains at least one suspicious macro spelling in `ULP_TXPKT_DATAMODIFY_G()` referencing `ULP_TXPKT_DATAMODIFY__M`; if used, that would be a compile-time failure unless another macro supplies the typo.

## Test/Build Signals

Compile coverage should catch missing endian helpers, malformed struct references, and unused typo-prone macros only when they are exercised by source code. Runtime validation comes from adapter probe, active/passive TCP offload setup, Tx checksum/LSO behavior, Rx packet classification, TCB read/write operations, firmware command replies, and TLS/iSCSI offload tests. Hardware or firmware mismatches would show up as bad CPL status codes, unexpected opcodes, wrong TIDs, queue stalls, invalid packet metadata, or failed offload connection establishment.
