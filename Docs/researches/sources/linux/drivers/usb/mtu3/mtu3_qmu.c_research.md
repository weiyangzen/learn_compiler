# Research: sources/linux/drivers/usb/mtu3/mtu3_qmu.c

## Purpose
This file implements the MediaTek MTU3 device-side Queue Management Unit. It manages DMA-backed General Purpose Descriptor rings for non-control endpoints, starts and stops TX/RX queues, converts between GPD virtual and DMA addresses, handles QMU completion interrupts, and recovers from QMU exception conditions such as checksum, length, and zero-length-packet handling.

## Important APIs and Data Structures
The exported entry points are `mtu3_qmu_init()`, `mtu3_qmu_exit()`, `mtu3_gpd_ring_alloc()`, `mtu3_gpd_ring_free()`, `mtu3_prepare_transfer()`, `mtu3_insert_gpd()`, `mtu3_qmu_start()`, `mtu3_qmu_stop()`, `mtu3_qmu_resume()`, `mtu3_qmu_flush()`, and `mtu3_qmu_isr()`. The important data objects are `struct mtu3`, `struct mtu3_ep`, `struct mtu3_request`, `struct mtu3_gpd_ring`, and `struct qmu_gpd`. Descriptor flags such as `GPD_FLAGS_HWO`, `GPD_FLAGS_IOC`, `GPD_FLAGS_BPS`, and ZLP bits control ownership, interrupt generation, bypass, and zero-length behavior.

## Control Flow
Initialization creates a DMA pool sized for one endpoint ring. Each endpoint allocates a zeroed ring and initializes enqueue/dequeue pointers. Queueing a request fills the current GPD with buffer address, length, next-GPD address, high-address extension bits, optional ZLP policy, then sets `HWO` last after a memory barrier. Starting a queue writes the ring DMA address into TX or RX QMU registers, enables endpoint DMA request generation, configures QMU exception masks, and asserts `QMU_Q_START`. Completion IRQ handling reads current hardware GPD pointers and walks completed descriptors from `dequeue` until hardware ownership or current-GPD boundary is reached, then calls `mtu3_req_complete()`. Exception handling logs and clears QMU error status and either bypasses failed RX GPDs or uses BMU-style TX ZLP recovery for older hardware limitations.

## Dependencies
The file depends on DMA pools, atomic register polling, MTU3 register helpers and constants, endpoint/request state from `mtu3.h`, and trace events from `mtu3_trace.h`. It relies on `mtu->gen2cp` to choose original versus extended-length GPD bit layouts and on little-endian descriptor fields consumed by hardware.

## Integration Points
Gadget queue/dequeue code calls the ring allocation, `mtu3_insert_gpd()`, start, stop, flush, and transfer-space helpers. The main MTU3 interrupt path calls `mtu3_qmu_isr()` for QMU status processing. Tracepoints `mtu3_prepare_gpd`, `mtu3_complete_gpd`, `mtu3_zlp_exp_gpd`, and `mtu3_qmu_isr` expose descriptor and interrupt state.

## Risks
Descriptor ownership ordering is critical: setting `HWO` before the descriptor is fully visible could let hardware consume stale fields. Ring-full detection reserves one descriptor, so callers must respect `mtu3_prepare_transfer()`. DMA-to-virtual conversion returns `NULL` for out-of-ring addresses, but some paths assume a valid current descriptor. ZLP handling differs between `gen2cp` and older SoCs, and the older length-error workaround depends on interrupt ordering and FIFO-empty polling.

## Test and Build Signals
Build signals include successful compilation with MTU3 gadget support and the compile-time assertion that `struct qmu_gpd` is 16 bytes. Runtime signals include successful DMA pool creation, endpoint ring allocation, QMU start without "Active Now" warnings, traceable GPD prepare/complete events, correct request `actual` lengths, and absence of QMU checksum/length error logs during bulk and zero-length transfer tests.
