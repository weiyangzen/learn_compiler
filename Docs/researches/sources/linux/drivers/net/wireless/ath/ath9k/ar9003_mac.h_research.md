# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9003_mac.h

## Purpose

`ar9003_mac.h` defines AR9003 EDMA descriptor layouts, descriptor identity/checksum bit masks, ISR secondary-bit remapping constants, and public MAC/EDMA helper prototypes. It is the local contract between AR9003 MAC implementation code and the rest of ath9k for TX descriptors, TX status entries, RX status entries, and status-ring setup.

## Important APIs/Data Structures

- Descriptor identity masks: `AR_DescId`, `AR_CtrlStat`, `AR_TxRxDesc`, `AR_TxQcuNum`, `AR_BufLen`, `AR_TxDescId`, and `AR_TxPtrChkSum` describe shared fields in control/status descriptors.
- TX control bits: `AR_LowRxChain`, `AR_Not_Sounding`, and `AR_PAPRDChainMask` are AR9003-specific descriptor-control fields used by `ar9003_mac.c`.
- ISR mapping constants `MAP_ISR_S2_*` define how secondary beacon/timer/watchdog interrupt bits are shifted into common ath9k interrupt flags.
- `struct ar9003_rxs`: packed, 4-byte-aligned RX status descriptor with `ds_info` and eleven status words.
- `struct ar9003_txc`: packed, 4-byte-aligned transmit control descriptor with descriptor info, link pointer, up to four data pointers and length controls, control words `ctl10` through `ctl23`, and padding to a 128-byte cache line.
- `struct ar9003_txs`: packed, 4-byte-aligned TX status descriptor with descriptor info and eight status words.
- Public functions include `ar9003_hw_attach_mac_ops()`, RX buffer/queue helpers, RX descriptor processing, TX status ring reset, and TX status ring setup.

## Control Flow

The header has no executable control flow, but it determines how `ar9003_mac.c` builds and consumes DMA-visible state. TX setup fills `struct ar9003_txc` fields in hardware order, including pointer checksum fields defined here. TX completion reads `struct ar9003_txs` from a ring owned by the hardware and extracts fields using these masks and shifts. RX completion receives an `struct ar9003_rxs` buffer and decodes it into common ath9k RX status. Interrupt handling uses the `MAP_ISR_S2_*` constants to translate `AR_ISR_S2` secondary interrupt bits into `ATH9K_INT_*` bits.

## Dependencies

This header assumes kernel integer types (`u32`, `u16`) and alignment/packing attributes are available from the broader ath9k include context. It references ath9k types declared elsewhere, including `struct ath_hw`, `struct ath_rx_status`, and `enum ath9k_rx_qtype`. It is included by `ar9003_mac.c` and `ar9003_hw.c`.

## Integration Points

- The descriptor structs must match the AR9003 hardware DMA format exactly and are shared with hardware through coherent or DMA-mapped memory managed outside this header.
- `ar9003_hw_attach_mac_ops()` is called by AR9003 hardware attach code to register MAC callbacks.
- Exported helper prototypes are used by driver code that allocates RX buffers, initializes EDMA RX pointers, decodes RX statuses, and configures the TX status ring.
- `AR9003TXC_CONST(_ds)` provides a typed cast for callers that need read-only access to TX control descriptors.

## Risks

- Any layout, packing, alignment, or padding change can break DMA descriptor interpretation. The 128-byte TX descriptor size is intentional and cache-line oriented.
- Bit masks and shifts are duplicated hardware knowledge; mismatches with register definitions used in C code can silently corrupt descriptor setup or status decoding.
- The public prototypes expose low-level EDMA operations. Callers must pass valid DMA addresses, ring sizes, and descriptor buffers; this header cannot enforce those invariants.
- ISR mapping constants are easy to misuse because some secondary bits are shifted left while others are shifted right in the implementation.

## Test/Build Signals

- Compile checks should ensure all users agree on the descriptor struct definitions and function prototypes.
- Descriptor-size assertions or hardware bring-up tests should verify `struct ar9003_txc`, `struct ar9003_txs`, and `struct ar9003_rxs` match the expected DMA ABI.
- Runtime tests should validate TX descriptor checksum/link updates, RX status decoding, and status-ring wraparound on real EDMA-capable AR9003 hardware.
