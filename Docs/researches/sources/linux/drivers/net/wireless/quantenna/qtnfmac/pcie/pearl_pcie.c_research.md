# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/pcie/pearl_pcie.c

## Purpose
This file implements the Pearl-family PCIe transport. It manages Pearl boot-data-area state, HDP/HHBM DMA descriptors, RX/TX rings, interrupts, NAPI receive, TX reclaim, firmware upload or flash boot, and chip-specific bus operations.

## Important APIs/Data Structures
The external entry is `qtnf_pcie_pearl_alloc`, which allocates `qtnf_bus` plus `qtnf_pcie_pearl_state` and installs callbacks. Important internal structures are `qtnf_pearl_bda`, `qtnf_pearl_tx_bd`, `qtnf_pearl_rx_bd`, `qtnf_pearl_fw_hdr`, and `qtnf_pcie_pearl_state`. Bus ops include control TX through the common PCIe path, data TX, TX timeout handling, metadata TX enablement, and RX start/stop.

## Control Flow
Probe sets bus ops, initializes firmware work, maps BDA/register bases, writes MSI state, initializes descriptor rings and RX buffers, configures HDP IRQ masks, requests IRQ, sets reclaim tasklet and NAPI, and initializes shared-memory IPC. TX maps skb data to DMA, fills a TX descriptor, writes its physical address to HDP host write registers, advances the ring, and reclaims completed descriptors. RX NAPI consumes completed RX descriptors, unmaps buffers, classifies frames through `qtnf_classify_skb`, delivers via GRO, and replenishes buffers. Firmware work signals RC state, optionally uploads firmware in CRC-checked blocks, waits for firmware and QLINK done bits, then calls `qtnf_pcie_fw_boot_done`.

## Dependencies
The file depends on Pearl register and IPC headers, PCI/DMA APIs, skb/NAPI/tasklet primitives, CRC32, circular-buffer helpers, shared-memory IPC, qtnf core RX classification, debugfs, and firmware loading.

## Integration Points
`pcie.c` selects this implementation for Pearl chip IDs and calls its probe/remove callbacks. `core.c` later uses the installed bus ops for data TX/RX. Hardware-bridge metadata is enabled through `data_tx_use_meta_set`, causing TX to append `qtnf_frame_meta_info` before DMA.

## Risks
Descriptor ring arithmetic, DMA map/unmap symmetry, interrupt masking, and RX buffer replenishment are critical. Firmware upload uses retry and sync state bits; missed state transitions lead to timeouts. Metadata TX must trim the skb again if the queue is busy. Remove resets the endpoint and frees transfer buffers only after activity has stopped.

## Test/Build Signals
This snapshot contains suspicious duplicate source lines, including a repeated local declaration in metadata TX and repeated skb allocation in firmware send; these should be compile/review signals. Runtime validation should include flashboot and host firmware upload, HDP IRQ counters, TX full/reclaim behavior, RX GRO delivery, metadata TX with hardware bridge, and clean reset/remove.
