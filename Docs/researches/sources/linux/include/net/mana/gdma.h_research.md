# Research: sources/linux/include/net/mana/gdma.h

## Purpose
This header defines the Generic DMA layer for Microsoft Azure Network Adapter devices. It describes hardware messages, queue formats, DMA-region and memory-registration commands, doorbells, event/completion queues, PCI context state, and exported GDMA management APIs.

## Important APIs and Data Structures
Core data structures are `struct gdma_context` for PCI BARs, MSI-X/xarray IRQ state, HWC/MANA/RDMA devices, shared memory, queue tables, workqueues, and capability flags; `struct gdma_dev` for per-device IDs and protection-domain/doorbell keys; `struct gdma_queue` and `struct gdma_queue_spec` for SQ/RQ/CQ/EQ state; `union gdma_doorbell_entry`, `struct gdma_wqe`, `struct gdma_cqe`, and `struct gdma_eqe` for hardware queue data; and many `*_req`/`*_resp` command structs for version negotiation, device registration, queues, DMA regions, PDs, MRs, and device memory. APIs include `mana_gd_create_*queue()`, `mana_gd_post_work_request()`, `mana_gd_send_request()`, DMA memory helpers, device register/deregister, suspend/resume, and debugfs helpers.

## Control Flow
Initialization verifies the VF driver protocol, maps BAR/shared-memory resources, creates the HWC, registers GDMA devices, and negotiates capabilities. Queue control creates DMA-backed queue memory, sends queue-create commands, posts WQEs, rings doorbells, polls CQEs/EQEs using owner bits, and destroys queues in reverse. Memory control creates DMA regions, adds pages when needed, creates MRs or device memory, then tears handles down through matching destroy commands. Service events schedule work from EQ notifications.

## Dependencies
It depends on Linux DMA mapping, netdevice, PCI, workqueue, debugfs, xarray, completion, mutex/spinlock, and the local `shm_channel.h`. Hardware-facing structs depend on exact alignment, bitfield layout, queue size constants, owner bits, and firmware protocol values.

## Integration Points
`gdma.h` is the foundation for `mana.h`, `hw_channel.h`, MANA ethernet, and MANA RDMA support. Ethernet queues, RDMA resources, HWC commands, shared-memory bootstrap, debugfs, suspend/resume, and service notifications all exchange `gdma_context`, `gdma_dev`, queues, and hardware command structs through this API.

## Risks
The main risks are ABI drift with firmware, incorrect WQE size/basic-unit accounting, queue owner-bit handling mistakes, DMA-region lifetime leaks, doorbell misuse, and races around IRQ/EQ lists or suspend state. Several structs are explicitly hardware data; field order, size, and alignment must not change casually.

## Test and Build Signals
Build signals are MANA ethernet/RDMA driver builds and sparse/compiler checks of hardware struct layout. Runtime signals include successful version verification, queue creation/destruction, CQ polling, EQ test events, DMA-region registration, suspend/resume, and no firmware status errors such as unsupported commands or more-entry loops mishandled.
