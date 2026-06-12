# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/pcie/topaz_pcie.c

## Purpose
This file implements the Topaz PCIe transport. It manages Topaz BDA boot handshakes, endian detection, descriptor rings, firmware and optional bootloader upload, MSI/INTx interrupt handling, NAPI receive, TX reclaim, power management, and Topaz-specific bus operations.

## Important APIs/Data Structures
The external entry is `qtnf_pcie_topaz_alloc`. Important structures include `qtnf_topaz_tx_bd`, `qtnf_topaz_rx_bd`, `qtnf_extra_bd_params`, `vmac_pkt_info`, `qtnf_topaz_bda`, and `qtnf_pcie_topaz_state`. Bus ops provide common control TX, Topaz data TX, TX timeout handling, and RX start/stop. BDA fields hold boot state, flags, DMA offset, descriptor bases/counts, interrupt state, request queue, and shared-memory IPC regions.

## Control Flow
Probe requests IRQ, disables it until firmware runtime, performs pre-init endian/flag handshake, initializes descriptor rings and RX buffers, sets reclaim tasklet/NAPI, and initializes shared-memory IPC. TX maps skb data, writes TX descriptor and BDA request entry, signals endpoint TX-done IRQ, advances the ring, and reclaims completed entries using the endpoint next-packet pointer. RX NAPI consumes non-empty descriptors, applies packet offset/length, classifies frames, delivers them with `netif_receive_skb`, periodically notifies the card of RX completion, and replenishes buffers. Firmware work may upload bootloader, then flashboot or upload firmware blocks through a coherent DMA buffer, waits for runtime/QLINK states, enables IRQ, and attaches core.

## Dependencies
The file depends on Topaz register and IPC headers, PCI/DMA APIs, firmware loader, circular-buffer helpers, workqueue/tasklet/NAPI, shared-memory IPC, qtnf core packet classification, debugfs, and power-management APIs.

## Integration Points
`pcie.c` selects this implementation for Topaz chip ID. `core.c` uses the installed bus ops after `qtnf_pcie_fw_boot_done`. Debugfs entries expose IRQ and packet/ring counters. Suspend/resume writes endpoint PM state and signals a Topaz PM interrupt.

## Risks
Topaz uses 32-bit DMA addressing and BDA request queues; address offsets and endian detection must be correct before firmware upload. TX queue stopping/waking depends on shared `txqueue_wake` state. RX descriptor wrap and packet offset handling are easy to get wrong. IRQ handling differs for MSI versus shared INTx and must avoid claiming unrelated INTx interrupts.

## Test/Build Signals
This snapshot has suspicious duplicate fragments, including a repeated `dma_mapping_error` line, duplicated `psize` declaration, and repeated block-size halving. These are build/review signals. Runtime tests should cover bootloader-needed and normal boot paths, flashboot and host firmware upload, endian detection, TX queue full/stop/wake, RX offset/length handling, MSI and legacy INTx, suspend/resume, and clean endpoint reset on remove.
