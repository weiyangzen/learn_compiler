# Research: sources/linux/drivers/scsi/be2iscsi/be_main.h

## Purpose

`be_main.h` is the central private header for the `be2iscsi` driver. It defines driver identity, supported device IDs, queue and memory sizing constants, MMIO doorbell bit layouts, memory descriptor indexes, core HBA/session/connection/task data structures, hardware WRB/CQE/PDU bitfield overlays, logging macros, and prototypes exported from `be_main.c` to companion driver files.

## Important APIs/Data Structures

Driver identity and platform constants include `DRV_NAME`, `BUILD_STR`, vendor/device IDs for BE2/BE3/Skyhawk adapters, default IO/session/SGE depths, host template sizing constants, ULP indexes, and feature/state bit definitions.

Memory management is described by `enum be_mem_enum`, `struct be_bus_address`, `struct mem_array`, and `struct be_mem_descriptor`. These are used by the main driver to size and track DMA fragments for WRBs, WRB handles, SGL handles, SGE pages, global PDU templates, async PDU buffers/rings/handles, and per-ULP async contexts.

The central runtime object is `struct beiscsi_hba`. It contains adapter parameters, hardware controller pointer, memory requirements, PCI BAR mappings, PCI device pointer, MSI-X names/counts, DMA descriptors, SGL handle pools and locks, CID/CRI maps, endpoint and connection tables, SCSI host pointer, iSCSI interfaces, firmware configuration, state bits, timers/work items, controller mailbox state, generation, interface handle, adaptive interrupt-coalescing state, IO task function pointer, and boot-session state.

Connection and task structures include `struct beiscsi_session`, `struct beiscsi_conn`, `struct beiscsi_io_task`, `struct sgl_handle`, `struct hwi_wrb_context`, `struct wrb_handle`, and `struct hwi_context_memory`. These bind libiscsi tasks/connections to hardware CIDs, WRB queues, SGL/ICD indexes, DMA BHS storage, and queue objects.

Hardware format definitions include raw `u32 dw[]` structures plus pseudo-`amap_*` bitfield layouts for iSCSI SGEs, WRBs, v2 WRBs, PDU templates, base PDUs, target context update WRBs, EQ entries, CQ doorbells, and default-PDU CQEs.

## Control Flow

The header does not execute control flow, but it encodes the data contracts that drive `be_main.c`. Probe fills `struct beiscsi_hba`, firmware configuration, memory descriptors, WRB contexts, async contexts, SGL pools, and CID maps. IO allocation stores task state in `struct beiscsi_io_task` and uses `struct wrb_handle` plus `struct sgl_handle` to submit hardware work. Completion code uses the CQE/PDU overlays and `BE_GET_CRI_FROM_CID()`/`BE_GET_ASYNC_CRI_FROM_CID()` mappings to return completions to the correct libiscsi task or connection.

The state macros define the main driver gating checks. `beiscsi_hba_in_error()` tests PCI, firmware timeout, UE, and TPE error bits; `beiscsi_hba_is_online()` requires no error state and the online bit set. These predicates are used in IO, management, interrupt, and recovery paths.

## Dependencies

The header includes Linux kernel, PCI, networking, module, SCSI, libiscsi, iSCSI protocol, and SCSI transport headers. It also includes `be.h`, which supplies adapter generation definitions and hardware support types. Many structures reference types defined in companion headers, including `struct be_ctrl_info`, `struct be_aic_obj`, `struct be_eq_obj`, `struct be_queue_info`, `struct mgmt_session_info`, and `struct iscsi_iface`.

Field access depends on `AMAP_GET_BITS`/`AMAP_SET_BITS` style helpers from the broader driver. The bitfield pseudo-structures are not normal C wire layouts for direct field access; they are metadata for offset and mask calculations.

## Integration Points

`be_main.h` is included by `be_main.c`, `be_mgmt.c`, and other `be2iscsi` sources. It exposes `alloc_wrb_handle()`, `free_mgmt_sgl_handle()`, `beiscsi_free_mgmt_task_handles()`, `hwi_ring_cq_db()`, `beiscsi_process_cq()`, `beiscsi_process_mcc_cq()`, and `beiscsi_start_boot_work()` for cross-file use.

The structures in this header bridge kernel subsystems and hardware firmware: `Scsi_Host` and libiscsi objects are stored beside PCI/MMIO state, DMA memory descriptors, firmware queue IDs, and CID/ICD/WRB mappings.

## Risks

The header hard-codes many queue sizes, bit shifts, descriptor indexes, and array limits. Incorrect changes can desynchronize firmware assumptions, DMA memory sizing, or bitfield encoding. `BE_MAX_SESSION` bounds CID maps and async CRI maps; supporting more firmware CIDs would require auditing these fixed-size arrays.

The pseudo-bitfield structures are fragile: they must match firmware layout exactly, and the BE2/BE3 versus v2/Skyhawk differences are easy to mix up. The `BE_SET_CID_TO_CRI` macro implicitly references a variable named `phba`, which makes it convenient but context-sensitive.

Several structures combine concurrency-sensitive state with lifecycle-sensitive pointers. Locking expectations are not enforced by types, so callers must know when to hold session locks, WRB locks, SGL locks, MCC locks, or async PDU locks.

## Test/Build Signals

Build signals include successful compilation of all `be2iscsi` translation units that include this header, no struct/prototype mismatches, and no missing external type definitions from companion headers. Runtime validation is indirect: successful probe memory sizing, WRB/SGL allocation, CQE decoding, sysfs attribute reads, task submission/completion, and recovery paths indicate that the header contracts match the implementation and firmware interface.
