# Research: sources/linux/drivers/scsi/fnic/cq_enet_desc.h

## Purpose

`cq_enet_desc.h` defines the 16-byte Ethernet completion queue descriptor formats used by the fnic receive and work queues. It provides inline decoding helpers that translate hardware-owned little-endian descriptor fields into driver-friendly queue numbers, completion indexes, packet flags, RSS metadata, VLAN state, checksum status, and FCoE-specific SOF/EOF/CRC indicators.

## Important APIs/Data Structures

- `struct cq_enet_wq_desc` models an Ethernet work queue completion with `completed_index`, `q_number`, reserved bytes, and `type_color`.
- `cq_enet_wq_desc_dec()` delegates the common descriptor decode to `cq_desc_dec()`.
- `struct cq_enet_rq_desc` models an Ethernet receive completion with packed completion flags, queue/RSS flags, RSS hash, bytes written, VLAN, checksum/FCoE metadata, generic flags, and `type_color`.
- `cq_enet_rq_desc_dec()` is the central receive descriptor decoder. It extracts SOP/EOP/FCoE/ingress flags, RSS type and hash, bytes written, truncation, VLAN stripped state, VLAN tag, checksum value, FCoE SOF/EOF/FC CRC/encoding error state, TCP/UDP/IP checksum bits, IP version bits, fragmentation, and FCS status.
- Bit masks such as `CQ_ENET_RQ_DESC_FLAGS_FCOE`, `CQ_ENET_RQ_DESC_BYTES_WRITTEN_MASK`, and `CQ_ENET_RQ_DESC_FCOE_EOF_MASK` define the hardware layout contract.

## Control Flow

The file has no standalone runtime flow. Callers pass a hardware completion descriptor to an inline decoder. The work queue path simply calls the shared `cq_desc_dec()` helper. The receive queue path first converts multi-byte descriptor words with `le16_to_cpu()` and `le32_to_cpu()`, calls `cq_desc_dec()` for shared fields, then conditionally interprets `checksum_fcoe` as either a normal checksum or FCoE SOF/EOF fields depending on the decoded FCoE bit.

## Dependencies

- Includes `cq_desc.h` for `struct cq_desc`, `cq_desc_dec()`, and queue/color field layout constants such as `CQ_DESC_Q_NUM_BITS`.
- Depends on Linux endian helpers and fixed-width kernel types available through the include chain.
- The FCoE interpretation aligns with FC/FCoE frame handling in the fnic discovery and FIP code, but this header only decodes hardware completion metadata.

## Integration Points

This header is expected to be used by fnic receive completion handlers that decide whether a received Ethernet frame is normal Ethernet, FCoE, or FIP/FCoE-related traffic. Its decoded FCoE, packet error, VLAN, checksum, and SOP/EOP values feed higher-level frame processing and receive buffer recycling.

## Risks

- `cq_enet_rq_desc_dec()` has a long positional output-parameter list, so call sites can easily swap arguments without compiler help.
- Correctness depends on hardware descriptor bit layout matching the masks exactly.
- The FCoE EOF extraction uses `desc->checksum_fcoe` directly in one expression after other fields are endian-converted; callers should be wary of host-endian assumptions if this code is changed.
- The decoder reports booleans as `u8`, not typed booleans, so downstream code must treat them consistently as 0 or 1.

## Test/Build Signals

- Build coverage should compile this header through fnic receive completion code with endian and sparse-style warnings enabled.
- Runtime signals include receive-path handling of VLAN-stripped frames, truncated packets, FIP/FCoE frames, and FCoE CRC/encoding errors.
- No direct unit test hook is present in this header; validation is mostly integration-level through descriptor decoding in the fnic receive path.
