# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4vf/sge.c

## Purpose

`sge.c` implements the Scatter Gather Engine data path for the Chelsio T4/T5/T6 SR-IOV virtual-function Ethernet driver. It owns TX descriptor production and reclaim, RX free-list refill and packet assembly, response-queue polling, interrupt handling, queue allocation/free, and SGE initialization/start/stop. The file is the VF driver's main bridge between Linux networking objects (`sk_buff`, NAPI, `net_device` queues) and Chelsio firmware/hardware work requests.

## Important APIs and Data Structures

- `t4vf_eth_xmit()` is the VF Ethernet `ndo_start_xmit` path. It validates packet size, picks the per-port TX queue, optionally inserts the VF VLAN, reclaims completed descriptors, builds firmware TX work requests, maps DMA for non-immediate packets, advances queue state, and rings the TX doorbell.
- `t4vf_ethrx_handler()` converts received packet gather lists into SKBs, handles checksum status and VLAN extraction, and dispatches packets through GRO or `netif_receive_skb()`.
- `t4vf_sge_alloc_rxq()` and `t4vf_sge_alloc_eth_txq()` allocate firmware-backed ingress/free-list and egress Ethernet queues, including software descriptors, DMA descriptor rings, BAR2 queue register mapping, and NAPI/interrupt binding.
- `t4vf_free_sge_resources()`, `t4vf_sge_start()`, `t4vf_sge_stop()`, and `t4vf_sge_init()` manage lifetime, timers, and SGE tunables.
- Local `struct tx_sw_desc` tracks the SKB and SGL pointer associated with a TX descriptor so completion reclaim can unmap and free it.
- Local `struct rx_sw_desc` tracks the RX page, DMA address, and low-bit software/hardware flags (`RX_LARGE_BUF`, `RX_UNMAPPED_BUF`) used for free-list entries.
- Queue structures from included adapter headers (`struct sge_txq`, `struct sge_eth_txq`, `struct sge_fl`, `struct sge_rspq`, `struct sge_eth_rxq`) carry producer/consumer indices, DMA rings, software descriptors, stats, NAPI state, and firmware context IDs.

## Control Flow

The TX path starts in `t4vf_eth_xmit()`: reject invalid packets, choose the SGE Ethernet TX queue from `skb_get_queue_mapping()`, reclaim finished descriptors, calculate WR flits/descriptors, stop the netdev queue if credits are low, build either an LSO or normal CPL TX packet, inline small packets or map/write an SGL for larger packets, record the SKB on the last descriptor, update producer indices, and ring the hardware doorbell. Descriptor reclamation is driven opportunistically from TX, by queue timers, and by egress-update responses.

The RX path starts at interrupt/NAPI response processing. `process_responses()` walks response descriptors, detects new responses, builds packet gather lists from free-list buffers, calls registered response handlers such as `t4vf_ethrx_handler()`, restores or consumes RX buffers, advances the response queue, and refills free lists. `t4vf_ethrx_handler()` uses GRO for eligible TCP packets and otherwise builds a normal SKB from the gather list before handing it to the network stack.

Queue allocation flows through firmware mailbox helpers declared in `t4vf_common.h`: RX queue setup allocates DMA rings/free lists, sends IQ/FL allocation commands, initializes response queue state, and arms interrupts; TX queue setup allocates the egress ring, asks firmware for an EQ, initializes software descriptor state, and maps queue doorbells. Free paths reverse firmware context allocation and DMA/software memory ownership.

## Dependencies

This file depends heavily on Linux networking, DMA, NAPI, interrupt, timer, and SKB APIs. It includes Chelsio VF common definitions (`t4vf_common.h`, `t4vf_defs.h`) and PF-shared hardware protocol headers (`t4_regs.h`, `t4_values.h`, `t4fw_api.h`, `t4_msg.h`). Runtime operations depend on adapter fields populated by `t4vf_hw.c`, especially SGE parameters, chip type, firmware resource limits, BAR2 queue register layout, and queue context IDs returned by firmware.

## Integration Points

- Exports the VF Ethernet transmit entry point and interrupt handlers used by adapter/netdev setup code.
- Uses firmware commands through `t4vf_wr_mbox()` for queue allocation/free and SGE setup.
- Integrates with Linux NAPI through per-response-queue `napi_struct` polling and GRO helpers.
- Integrates with DMA mapping via `dma_map_single()`, `skb_frag_dma_map()`, `dma_unmap_*()`, and page reference management.
- Shares queue mechanics with Chelsio inline crypto code through analogous helpers and, in the broader driver, exported cxgb4-style helper routines.

## Risks

- Ring wrap handling is intricate for inline data and SGLs; pointer arithmetic around `q->stat` and `q->desc` is a high-risk area for descriptor corruption.
- DMA ownership rules are strict: RX pages must be unmapped before CPU use or transfer to SKB fragments, and TX SKBs must only be freed after safe completion or immediate copy.
- Queue stop/wake thresholds must match worst-case descriptor demand; underestimation can overrun rings, while overestimation can stall networking.
- Firmware/chip-generation differences, especially T4 versus later BAR2 doorbells and packet/header formats, create compatibility risks.
- Low-bit flags stored in RX DMA addresses rely on alignment and hardware buffer-size encoding assumptions.

## Test and Build Signals

Useful build signals are successful kernel compilation of the `cxgb4vf` driver with Chelsio firmware protocol headers in sync and no sparse/endian warnings in descriptor fields. Runtime signals include clean VF probe, successful RX/TX queue allocation, functioning MSI/MSI-X interrupts, no DMA mapping leaks, stable TX queue wakeups under saturation, GRO and checksum accounting working on RX, and no stalls from the TX reclaim timer. Packet tests should cover small immediate TX, fragmented TX, TSO, VLAN insertion/extraction, RX checksum modes, free-list starvation/refill, and queue wraparound.
