# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2800mmio.h

## Purpose
`rt2800mmio.h` declares the MMIO-facing RT2800 queue, descriptor, interrupt, and initialization interface. It also defines TX/RX ring descriptor field layouts used by MMIO devices.

## Important APIs/Data Structures
The header defines queue register offset helpers such as `TX_BASE_PTR()`, `TX_MAX_CNT()`, `TX_CTX_IDX()`, and `TX_DTX_IDX()`. It defines descriptor sizes `TXD_DESC_SIZE` and `RXD_DESC_SIZE`, plus TXD/RXD word fields for DMA pointers, segment lengths, last-segment flags, DMA ownership, WIV, QSEL, checksum offload fields, RX error flags, cipher status, L2 padding, AMPDU, and PLCP/RSSI indicators. It declares MMIO handlers for DMA done indexing, TXWI lookup, descriptor writing, RX completion filling, tasklets, IRQ toggling, queue operations, entry state, queue/register initialization, and radio enable.

## Control Flow
The constants in this header are consumed by `rt2800mmio.c` when formatting TX descriptors, interpreting RX descriptors, and programming ring registers. Bus drivers do not generally manipulate descriptor fields directly; they register the declared functions through their operation tables.

## Dependencies
The field macros rely on `FIELD32` and descriptor helpers from the rt2x00 register/queue infrastructure. Function declarations rely on `struct rt2x00_dev`, `struct data_queue`, `struct queue_entry`, `struct txentry_desc`, `struct rxdone_entry_desc`, `struct tasklet_struct`, and `enum dev_state`.

## Integration Points
`rt2800pci.c` and `rt2800soc.c` include this header and wire the declared functions into `rt2800_ops` and `rt2x00lib_ops`. The descriptor definitions provide the shared hardware ABI between software rings and the RT2800 MMIO DMA engine.

## Risks
Descriptor bit definitions are hardware ABI. Incorrect masks, sizes, or queue register offsets can cause DMA corruption, lost completions, bad crypto flags, or RX size errors. The TX queue index mapping includes a special management queue index, so consumers must preserve the same queue ID assumptions.

## Test/Build Signals
Compile coverage comes from MMIO, PCI, and SoC drivers. Runtime validation includes successful DMA ring setup, TX/RX descriptors visible in debug dumps, correct RX error/cipher flag propagation to mac80211, and stable queue indices under load.
