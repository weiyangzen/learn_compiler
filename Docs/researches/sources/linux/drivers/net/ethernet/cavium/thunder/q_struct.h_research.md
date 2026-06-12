# Research: sources/linux/drivers/net/ethernet/cavium/thunder/q_struct.h

## Purpose
This header is the hardware ABI description for Thunder NIC queue descriptors and queue configuration registers. It defines protocol, RSS/CPI, completion, send, receive-buffer, TCP reassembly, and queue configuration bitfields that the VF queue code writes into DMA rings or register payloads and that completion processing reads back from hardware.

## Important APIs/Data Structures
- Protocol enums include L3/L4 type values, RSS algorithms, RSS hash configuration, CPI algorithms, CQE types, CQE send status values, RX TCP status/end reasons, and RX error levels/opcodes.
- `struct cqe_rx_t`, `struct cqe_send_t`, `struct cqe_rx_tcp_t`, and `struct cqe_rx_tcp_err_t` describe completion queue entries.
- `union cq_desc_t` provides a 512-byte CQ descriptor view compatible with RX, TX, and TCP reassembly completions.
- `struct rbdr_entry_t` is the receive buffer descriptor ring entry carrying a buffer address.
- `struct rx_hdr_t` and `struct rbe_tcp_cnxt_t` describe receive steering and TCP reassembly-related hardware formats.
- Send subdescriptor types include CRC, gather, immediate, memory, and header descriptors, with `struct sq_hdr_subdesc` carrying checksum, TSO, CQE, timestamp, and total-length controls.
- Queue register payloads `struct rq_cfg`, `struct cq_cfg`, `struct sq_cfg`, `struct rbdr_cfg`, and `struct qs_cfg` map software fields into hardware configuration registers.

## Control Flow
This file has no executable code. At runtime, `nicvf_queues.c` casts SQ ring entries to `struct sq_hdr_subdesc`, `struct sq_gather_subdesc`, and `struct sq_imm_subdesc` while building TX packets. It casts CQ ring entries to `struct cqe_rx_t` or `struct cqe_send_t` while `nicvf_main.c` dispatches RX, TX, and PTP completions. Queue configuration functions fill the register bitfield structures and write their `u64` representation to hardware.

## Dependencies
- `<asm/byteorder.h>` style bitfield definitions are required indirectly by the endian-specific struct layouts.
- `nicvf_queues.h` consumes these definitions for descriptor access macros and queue state.
- `nicvf_main.c` and `nicvf_queues.c` depend on the exact enum values and bitfield positions for hardware interpretation.

## Integration Points
- RX completion handling reads `cqe_type`, `rb_cnt`, RSS metadata, VLAN metadata, error fields, packet lengths, and buffer pointers from `struct cqe_rx_t`.
- TX completion handling reads `sq_idx`, `sqe_ptr`, `send_status`, and `ptp_timestamp` from `struct cqe_send_t`.
- TX descriptor construction writes `SQ_DESC_TYPE_HEADER`, `SQ_DESC_TYPE_GATHER`, `SQ_DESC_TYPE_IMMEDIATE`, checksum controls, TSO controls, `post_cqe`, `dont_send`, and timestamp bits.
- Queue programming writes `rq_cfg`, `cq_cfg`, `sq_cfg`, `rbdr_cfg`, and `qs_cfg` values directly to NIC registers.

## Risks
- The bitfield layouts are endian-specific; any build configuration without the expected endian macros fails, and any mismatch with hardware layout causes silent packet corruption.
- These structures are hardware contracts, not internal-only C objects; padding, field widths, and enum numeric values must remain stable.
- Several completion and descriptor formats are interpreted by pointer casts from DMA memory, so alignment and descriptor size assumptions from `nicvf_queues.h` must stay synchronized.
- `union cq_desc_t` reserves a full 64 `u64` words, matching the 512-byte CQ descriptor size; shrinking it would break CQ indexing.

## Test/Build Signals
- Compile signals include successful builds of queue code on both endian paths supported by the architecture configuration.
- Runtime signals include correct RX metadata interpretation, valid TX completions, checksum/TSO offload behavior, PTP timestamp completion decoding, and absence of descriptor format errors reported by CQE TX status.
