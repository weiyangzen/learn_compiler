# Research: sources/linux/drivers/net/wireless/broadcom/b43legacy/xmit.h

## Purpose
This header defines b43legacy firmware TX/RX wire formats, PLCP header wrappers, TX/RX status bitfields, QoS constants, transmit/receive APIs, and firmware/raw key-index conversion helpers.

## Important APIs/Data Structures
Major structures are `struct b43legacy_plcp_hdr4`, `struct b43legacy_plcp_hdr6`, `struct b43legacy_txhdr_fw3`, `struct b43legacy_txstatus`, `struct b43legacy_hwtxstatus`, and `struct b43legacy_rxhdr_fw3`. Macros define MAC/PHY TX control bits, RX PHY/MAC status bits, RX channel decoding, TX suppression reasons, and QoS parameter indexes. APIs declare PLCP encoding, TX header generation, RX handling, TX status handling, TX suspend/resume, and QoS init.

## Control Flow
The header shapes the TX/RX flow implemented in `xmit.c`: transport code generates a firmware header before posting packets, RX code parses firmware headers and status bits, and status code maps hardware completion into mac80211. Inline key-index helpers switch behavior based on firmware revision to translate hardware key indexes.

## Dependencies
It includes `main.h`, so it depends on b43legacy core structures and mac80211-visible state. The packed structures are consumed by PIO/DMA transport code and firmware-facing queues.

## Integration Points
`pio.c`, `dma.c`, interrupt handling, and the main b43legacy data path include this header. It is the ABI between b43legacy software queues and legacy firmware v3 packet descriptors.

## Risks
Packed layout and bit definitions are firmware ABI; any padding or endian change breaks packet exchange. Key-index conversion depends on a firmware revision cutoff noted as uncertain, so changing it can break encryption on old firmware. Consumers must preserve retry-count conventions used by TX status handling.

## Test/Build Signals
Compile all b43legacy transport modes. Runtime validation should include descriptor layout-sensitive TX/RX, encryption key index mapping across firmware revisions, rate reporting, and RX status decoding.
