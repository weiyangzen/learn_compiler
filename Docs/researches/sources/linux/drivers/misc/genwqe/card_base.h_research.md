# Research: sources/linux/drivers/misc/genwqe/card_base.h

## Purpose

This header defines the shared internal interfaces and core data structures for the GenWQE driver. It describes card state, PCI IDs, debug/FFDC data, DMA mappings, DDCB queue/request state, per-open file state, and cross-file function prototypes.

## Important APIs/Data Structures

- Constants define MSI count, maximum VFs/functions/cards, DDCB queue sizing, timeout defaults, health-check interval, GenWQE PCI IDs, and required SLU architecture.
- `struct genwqe_reg` represents register dump entries.
- `enum genwqe_dbg_type` identifies debug/FFDC units and dump types.
- Error injection flags model hardware read failure, bus reset failure, fatal GFIR, and informational GFIR.
- `enum dma_mapping_type` and `struct dma_mapping` describe raw, temporary SGL, and pinned SGL mappings.
- `struct ddcb_queue` stores queue indices, sequence/count statistics, DMA addresses, request arrays, wait queues, locks, and register offsets.
- `struct genwqe_ffdc` stores captured register buffers.
- `struct genwqe_dev` is the central card descriptor for state, queues, health thread, PCI resources, char-device fields, debugfs roots, register IDs, open files, and debug parameters.
- `enum genwqe_requ_state`, `struct genwqe_sgl`, `struct ddcb_requ`, and `struct genwqe_file` model request execution, scatter-gather translation, and per-file state.

## Control Flow

- `genwqe_mapping_init()` zeroes a mapping and sets the mapping type and default write flag.
- `genwqe_get_slu_id()` extracts the SLU architecture byte from `cd->slu_unitcfg`.
- `dma_mapping_used()` checks whether a mapping object currently owns a nonzero-sized mapping.
- `genwqe_is_privileged()` returns the PF/privileged-access decision stored in `struct genwqe_dev`.
- The remaining declarations connect `card_base.c` lifecycle code to service-layer, DDCB, device, debugfs, sysfs, register, FFDC, DMA, and utility implementations in the GenWQE object bundle.

## Dependencies

- Linux kernel headers for cdev, PCI, semaphores, uaccess, MMIO, debugfs, slab allocation, and core types.
- Public GenWQE UAPI from `<linux/genwqe/genwqe_card.h>`.
- Internal register and driver definitions from `genwqe_driver.h`.
- Cross-file implementations from the GenWQE Makefile object list.

## Integration Points

- Included by GenWQE implementation files to share `struct genwqe_dev` and request/queue contracts.
- Exposes prototypes used across `card_base.c`, device operations, DDCB execution, sysfs, debugfs, and utility code.
- Bridges kernel-internal driver state with UAPI structures such as `struct genwqe_ddcb_cmd` and `struct genwqe_debug_data`.
- Encodes PF/VF behavior and privileged access assumptions used by lifecycle and register paths.

## Risks

- `struct genwqe_dev` is broad shared state; changes can affect PCI lifecycle, DDCB execution, debugfs, sysfs, and file handling simultaneously.
- Queue fields mix hardware register offsets, DMA memory, request pointers, and statistics, so initialization order is critical.
- DMA mapping structures track user memory, kernel mappings, pinned pages, and writeback policy; mismatched setup/free paths risk leaks or stale DMA access.
- The privileged detection result gates sensitive operations but is stored as mutable state.
- Constants such as queue depth and timeouts are compile-time defaults but are also surfaced through debugfs in the wider driver.

## Test/Build Signals

- Build signal: all GenWQE source files must agree with these declarations, and the composite object should link without unresolved symbols.
- Compile signal: changes to structure fields should trigger compile errors in dependent files if cross-file users are updated incompletely.
- Runtime signal: DDCB queue execution, user memory mapping, debugfs FFDC dumps, and PCI recovery paths all exercise structures declared here.
- Configuration signal: constants here should align with Kconfig defaults and hardware limits, especially maximum VFs and card count.
