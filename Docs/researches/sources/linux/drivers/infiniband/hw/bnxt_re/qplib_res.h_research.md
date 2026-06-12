# Research: sources/linux/drivers/infiniband/hw/bnxt_re/qplib_res.h

## Purpose

`qplib_res.h` is the resource-manager interface for the Broadcom NetXtreme-E RoCE qplib layer. It defines the shared resource objects used by slow-path and queue-management code: chip capability context, page-buffer-list backed hardware queues, protection-domain and SGID tables, DPI/doorbell mappings, statistics DMA buffers, virtual-function resource limits, and top-level qplib resource state. It also provides inline helpers for chip generation checks, queue element addressing, producer/consumer index maintenance, doorbell writes, and feature-flag interpretation.

## Important APIs and Data Structures

- `struct bnxt_qplib_chip_ctx` stores chip identity, firmware/HWRM interface details, hardware stats sizing, HWRM timeout, doorbell-stat register offset, and `struct bnxt_qplib_drv_modes` values such as WQE mode, DB push, DBR pacing, toggle bits, and RoCE mirror support.
- `struct bnxt_qplib_db_pacing_data` describes doorbell pacing state and hardware FIFO/threshold register fields.
- `struct bnxt_qplib_pbl`, `struct bnxt_qplib_sg_info`, `struct bnxt_qplib_hwq_attr`, and `struct bnxt_qplib_hwq` model DMA-backed hardware queues and PBL levels. `bnxt_qplib_hwq` carries PBL arrays, convenient virtual/DMA pointers, queue depth, entry size, entries per page, producer/consumer state, completion phase bit, user flag, and padding metadata.
- `struct bnxt_qplib_db_info` binds a queue to public/private doorbell MMIO addresses, an XID, max slot, flags, and arm toggle state.
- `struct bnxt_qplib_pd_tbl`, `struct bnxt_qplib_sgid_tbl`, and `struct bnxt_qplib_dpi_tbl` are allocation tables for PDs, SGIDs, and doorbell page indexes. SGID state includes software GID entries, firmware hardware IDs, active count, context, and VLAN markers.
- `struct bnxt_qplib_ctx` aggregates the major hardware context tables for QP, MRW, SRQ, CQ, timer, TQM, stats, extended stats, and VF resource limits.
- `struct bnxt_qplib_res` is the top-level qplib resource object that connects PCI, netdev, bnxt_en, RCFW, device attributes, chip context, PD/SGID/DPI tables, priority/VF state, and optional DB pacing data.
- Declared resource APIs include HWQ allocation/free, PD and DPI allocation/free, resource init/cleanup, hardware context allocation/free, DB BAR map/unmap, atomic capability determination, and stats-context allocation/free.
- Inline APIs include `bnxt_qplib_is_chip_gen_p5()`, `bnxt_qplib_is_chip_gen_p7()`, `bnxt_qplib_get_hwq_type()`, `bnxt_qplib_get_ring_type()`, `bnxt_qplib_get_qe()`, `bnxt_qplib_get_prod_qe()`, `bnxt_qplib_hwq_incr_prod()`, `bnxt_qplib_hwq_incr_cons()`, `bnxt_qplib_ring_db*()`, and capability helpers such as `_is_relaxed_ordering_supported()`.

## Control Flow

The header does not implement long flows, but its inlines define common control decisions. Chip generation helpers classify P5/P7 device families and feed queue/ring type selection. Queue access helpers translate an abstract queue index into a PBL page number plus page-local entry offset, then return the entry pointer. Producer/consumer increment helpers advance indices and toggle epoch bits when wrapping. Doorbell helpers encode XID, path, doorbell type, valid bit, index, epoch, and optional toggle into either 32-bit legacy completion doorbells or 64-bit DBC doorbells. Notification queue doorbells dispatch to 64-bit DBC on P5/P7 chips and to legacy 32-bit completion doorbells otherwise.

## Dependencies

This header depends on Linux and driver types rather than standing alone. It includes `<linux/bnxt/ulp.h>` and references `struct pci_dev`, `struct net_device`, `struct ib_umem`, DMA addresses, `void __iomem`, spinlocks, mutexes, and kernel MMIO writers. It relies on constants from other bnxt RoCE hardware interface headers, including DBC doorbell field masks, ring allocation types, completion doorbell masks, and CREQ capability bits. It also forward-declares or references qplib types implemented elsewhere, especially `struct bnxt_qplib_rcfw`, `struct bnxt_qplib_dev_attr`, and `struct bnxt_qplib_pd`.

## Integration Points

`qplib_sp.c` uses `bnxt_qplib_res`, `bnxt_qplib_chip_ctx`, SGID table state, HWQ allocation attributes, chip-generation helpers, and feature helpers while issuing slow-path firmware commands. Queue, CQ, SRQ, QP, and MR code in the same driver family use the HWQ and DB helpers for ring memory and notification. Resource allocation code outside this file is expected to implement the declared functions and populate the tables consumed by higher layers. The doorbell helpers are a hardware integration point because they directly write to mapped DB BAR addresses with firmware-defined encodings.

## Risks

- Many helpers assume ring depths and `max_elements` values are power-of-two compatible; bad allocation parameters would make `HWQ_CMP()` and `HWQ_FREE_SLOTS()` misleading.
- Doorbell encoding mixes raw producer/consumer indexes, epoch bits, type fields, and toggle bits; an incorrect `max_slot`, stale flags, or wrong chip-generation branch can notify hardware with an invalid index.
- `bnxt_qplib_get_qe()` trusts that `pbl_ptr`, `qe_ppg`, and `element_size` have been initialized consistently and does no bounds checking.
- SGID and DPI tables expose lock fields in `bnxt_qplib_res`, but table users must take the right locks; the resource header itself cannot enforce synchronization.
- Capability helpers depend on firmware-defined bit masks from hardware interface headers. A mismatch between firmware response layout and these tests can enable unsupported paths such as extended stats, unified MR allocation, CQ coalescing, rate limiting, or RoCE mirror.

## Test and Build Signals

Build coverage should include this header through all bnxt_re compilation units that include resource definitions and doorbell helpers. Useful signals are successful compilation against the local `roce_hsi.h` constants, no sparse warnings around `__iomem` writes and DMA addresses, and no type-size issues for 64-bit doorbells. Runtime signals include successful resource initialization, queue allocation/free, PD/DPI allocation, CQ/NQ/SRQ doorbell operation, and capability-dependent paths matching firmware responses on P5, P7, and older chips.
