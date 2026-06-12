# Research: sources/linux/drivers/net/ethernet/samsung/sxgbe/sxgbe_desc.c

## Purpose
`sxgbe_desc.c` implements descriptor operation callbacks for Samsung SXGBE TX/RX normal and context descriptors. It abstracts bitfield manipulation for ownership, lengths, checksum offload, TSO, VLAN tags, timestamps, RX status decoding, and statistics updates.

## Important APIs/Data Structures
- `sxgbe_get_desc_ops()` returns the static `desc_ops` table.
- TX normal descriptor helpers operate on `struct sxgbe_tx_norm_desc`.
- RX normal descriptor helpers operate on `struct sxgbe_rx_norm_desc`.
- TX/RX context helpers operate on `struct sxgbe_tx_ctxt_desc` and `struct sxgbe_rx_ctxt_desc`.
- `sxgbe_rx_wbstatus()` and `sxgbe_rx_ctxt_wbstatus()` update `struct sxgbe_extra_stats` from descriptor write-back fields.

## Control Flow
TX setup initializes ownership clear, optionally enables TSO, fills first-descriptor flag, buffer length, packet length, checksum insertion mode, VLAN control, timestamp request, and ownership. Closing a TX descriptor marks last descriptor and interrupt-on-completion. Releasing a descriptor zeroes the whole descriptor.

TX context helpers mark context descriptors, set owner, MSS, VLAN/inner-VLAN metadata, timestamp fields, and context completion/error bits. RX initialization gives descriptors to hardware and optionally sets interrupt-on-completion. RX write-back helpers return owner, first/last descriptor, frame length, checksum status, and error status.

RX status decoding first defaults checksum to `CHECKSUM_UNNECESSARY`. If the descriptor has an error summary, it maps L2/IP/payload/overflow errors to `-EINVAL` or `CHECKSUM_NONE` and increments counters. Without an error summary, it classifies L2 packet type counters. It always classifies L3/L4 type and filter-match/fail counters. RX context write-back records timestamp drops and PTP message type counters, while timestamp helpers validate and assemble 64-bit timestamps.

## Dependencies
The file depends on bitops, MMIO-related includes, netdevice/PHY headers, and the local common, DMA, and descriptor headers. Error and packet type constants come from `sxgbe_common.h`; descriptor layouts come from `sxgbe_desc.h`.

## Integration Points
The main SXGBE TX/RX paths outside this file use `desc_ops` to prepare descriptors before DMA and interpret descriptor write-back after interrupts/NAPI. Etthool statistics expose counters populated here. PTP timestamp handling depends on RX/TX context helper behavior.

## Risks
Descriptor bitfields are compiler- and layout-sensitive and must exactly match hardware format. `sxgbe_get_rx_frame_len()` returns the raw packet length field, so callers must know whether hardware includes FCS or padding. Error status decoding logs "Invalid" packet types but continues, which may hide unexpected hardware encodings. Several context/VLAN setters only act when validity flags are true and otherwise leave old fields untouched unless descriptors were cleared. RX checksum status defaults optimistic and is downgraded only for selected errors.

## Test/Build Signals
Build signals include successful construction of `desc_ops` against `sxgbe_desc_ops`. Runtime signals include clean TX completion, RX packet length/first/last handling, checksum offload correctness, TSO behavior, VLAN tag insertion, PTP timestamp availability, and ethtool statistics increasing for expected packet/error classes.
