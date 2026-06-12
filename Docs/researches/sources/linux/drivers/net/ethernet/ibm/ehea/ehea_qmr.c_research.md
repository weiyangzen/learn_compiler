# Research: sources/linux/drivers/net/ethernet/ibm/ehea/ehea_qmr.c

## Purpose

This file implements eHEA queue and memory-region management. It allocates kernel queue pages, registers them with firmware, creates and destroys CQ/EQ/QP resources, maintains the sparse physical-memory bus map, registers the kernel memory region, creates shared memory regions, and retrieves firmware error data.

## Important APIs/Data Structures

- `hw_queue_ctor`, `hw_queue_dtor`, and `hw_qpageit_get_inc` manage page-backed `struct hw_queue` storage.
- Public queue APIs are `ehea_create_cq`, `ehea_destroy_cq`, `ehea_create_eq`, `ehea_destroy_eq`, `ehea_poll_eq`, `ehea_create_qp`, and `ehea_destroy_qp`.
- Bus-map state is held in the static `ehea_bmap`, guarded by `ehea_busmap_mutex`, with `ehea_mr_len` tracking registered memory span.
- Memory APIs are `ehea_create_busmap`, `ehea_destroy_busmap`, `ehea_add_sect_bmap`, `ehea_rem_sect_bmap`, `ehea_map_vaddr`, `ehea_reg_kernel_mr`, `ehea_rem_mr`, and `ehea_gen_smr`.
- `ehea_error_data` wraps hcall error-data retrieval and extracts AER/AERR status.

## Control Flow

Queue creation allocates a driver object, asks firmware for a resource, allocates kernel queue pages, registers each queue page with firmware, resets queue iteration state, and initializes CQ/EQ event state as needed. QP creation repeats that pattern for send and receive queues based on the negotiated `rq_count`. Destroy paths unmap EPAs, disable QPs where needed, free firmware resources, destroy queue pages, and fall back to forced free after `H_R_STATE` errors.

Memory registration first walks system RAM into a three-level section bitmap. `ehea_reg_kernel_mr` allocates a firmware MR for the bus-map address window, iterates populated sections, batches page physical addresses in groups of `EHEA_MAX_RPAGE`, and registers them with firmware. Memory hotplug helpers add or remove sections from the bitmap so `ehea_main.c` can re-register MRs around DLPAR memory changes.

## Dependencies

The file depends on `ehea.h`, `ehea_qmr.h`, and `ehea_phyp.h` for data structures, inline queue operations, and hypervisor calls. It uses kernel memory allocation, physical address translation, `walk_system_ram_range`, sparsemem section constants, mutexes, and prefetch-aware queue helpers.

## Integration Points

`ehea_main.c` calls this file to create adapter notification EQs, per-port EQ/CQ/QP resources, register adapter and per-port memory regions, remap SKB virtual addresses for WQEs, rebuild MRs during memory hotplug, and free firmware resources during teardown. `ehea_qmr.h` exposes the polling/posting inline helpers that operate on queues allocated here.

## Risks

Queue registration has complex unwind paths: failures after partial firmware registration must free both firmware resources and allocated pages. The bus map is global and hotplug-sensitive, so concurrent memory notifier activity requires the mutex discipline seen here and in `ehea_main.c`. Memory-region registration depends on `SECTION_SIZE_BITS >= EHEA_SECTSIZE` and correct hugepage/section handling; wrong mappings can make DMA addresses invalid.

## Test/Build Signals

Build signals include successful compilation with sparsemem constants and hcall prototypes. Runtime signals include successful CQ/EQ/QP creation during netdev open/probe, event and completion queues polling valid entries, `ehea_map_vaddr` returning non-`EHEA_INVAL_ADDR` for registered SKBs, memory hotplug add/remove paths rebuilding MRs, and destroy paths completing without `destroy * failed` errors.
