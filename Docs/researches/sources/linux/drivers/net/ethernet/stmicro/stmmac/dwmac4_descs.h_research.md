# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac4_descs.h

## Purpose
This header defines the DWMAC4 DMA descriptor bit layout for transmit, receive, context, timestamp, VLAN, TSO, split-header, secondary address, and time-based scheduling fields. It is the descriptor-format contract consumed by `dwmac4_descs.c` and stmmac ring code.

## Important APIs/Data Structures
The header defines TDES and RDES masks/flags for buffer sizes, VLAN tags, checksum insertion, TCP segmentation, slot numbers, source address insertion, descriptor ownership, first/last segment, context type, error summary, timestamp status, packet sizes, RX header status, IP/PTP metadata, filter failures, and launch-time fields in enhanced descriptors.

## Control Flow
There is no executable flow. The macros are used in descriptor preparation and completion paths to set ownership, identify context descriptors, determine frame length, extract VLAN tags, classify PTP packets, detect checksum and MAC errors, and program context descriptors for MSS, VLAN insertion, and TBS.

## Dependencies
It depends on Linux bitfield helpers such as `BIT` and `GENMASK`, and on descriptor structure definitions available through stmmac/common headers included by users. It is tightly coupled to the Synopsys DWMAC4 descriptor layout.

## Integration Points
`dwmac4_descs.c` is the primary consumer. The stmmac TX/RX path indirectly depends on these definitions through `dwmac4_desc_ops`. DWMAC4 DMA and MAC setup must enable features such as TSO, TBS, VLAN insertion, and split header before corresponding descriptor bits are meaningful.

## Risks
Descriptor bit changes can corrupt DMA-visible memory semantics and cause packet loss, data corruption, or incorrect checksum/timestamp reporting. Some fields share bits depending on descriptor direction or context mode, so reuse must be checked against the descriptor type. Endianness conversion in users assumes these masks apply after `le32_to_cpu()`.

## Test/Build Signals
Build signal is successful compilation of DWMAC4 descriptor users. Runtime signals include descriptor ownership transitions, RX/TX error accounting, VLAN and timestamp behavior, TSO correctness, split-header length extraction, secondary buffer address handling, and TBS launch-time scheduling.
