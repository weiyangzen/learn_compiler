# Research: sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2P.h

## Purpose
`gaudi2P.h` is the private Gaudi2 driver contract shared across the Gaudi2 implementation files. It centralizes firmware filenames, queue and engine counts, memory-map constants, capability bit layouts, internal enumerations, and the main `struct gaudi2_device` declaration. The header acts as the bridge between generic habanalabs core types and Gaudi2-specific topology, sizing, and state tracking.

## Important APIs/data structures
- `struct gaudi2_device` is the main ASIC-private state container. In the visible portion it tracks mapped user-visible blocks, queue-test buffers, hardware capability bitmaps (`hw_cap_initialized`, `dec_hw_cap_initialized`, `tpc_hw_cap_initialized`, `nic_hw_cap_initialized`), ARC activity masks, and event statistics arrays sized by `GAUDI2_EVENT_SIZE`.
- `struct dup_block_ctx` describes a reusable initialization pattern for duplicated hardware blocks: callback, base address, per-block stride, per-instance stride, enabled mask, and block/instance counts.
- Enumerations define stable IDs used across the driver: `gaudi2_tpc_id`, `gaudi2_dec_id`, `gaudi2_edma_id`, `gaudi2_hbm_id`, `gaudi2_dma_core_id`, `gaudi2_irq_num`, reserved SOB/MON/CQ IDs, and `gaudi2_block_types`.
- Exported helper declarations such as `gaudi2_coresight_init`, `gaudi2_debug_coresight`, `gaudi2_halt_coresight`, `gaudi2_init_blocks`, and `gaudi2_is_hmmu_enabled` make the header the declaration point for major Gaudi2 subsystems.
- Capability and topology macros are foundational data definitions: queue counts (`NUMBER_OF_*_QUEUES`), aggregated counts (`NUMBER_OF_HW_QUEUES`, `NUMBER_OF_QUEUES`, `NUMBER_OF_DEC`), user-mapped block ranges, HBM count, virtual-address windows, and the `HW_CAP_*` bit assignments.

## Control flow
- This header does not implement runtime flow directly, but it shapes control flow in the `.c` files by defining the IDs and masks those files switch over or index with.
- Queue-management, interrupt-routing, hardware-binning, and coresight paths rely on the enum order here staying aligned with array initializers in implementation files.
- The static assertions and validation-style macros (`IS_MAX_PENDING_CS_VALID`, `static_assert(GAUDI2_IRQ_NUM_USER_FIRST > ...)`) serve as compile-time control guards that stop invalid topologies from building.

## Dependencies
- Includes UAPI and driver-private headers: `uapi/drm/habanalabs_accel.h`, `../common/habanalabs.h`, `linux/habanalabs/hl_boot_if.h`, and several Gaudi2 include files for registers, packets, firmware interfaces, and async events.
- Depends on register-space macros such as `mmDCORE0_SYNC_MNGR_OBJS_*` and device-topology macros like `NUM_OF_DCORES`, `NUM_OF_DEC_PER_DCORE`, `NIC_NUMBER_OF_ENGINES`, and `NUM_ARC_CPUS` coming from included Gaudi2 headers.
- Uses common kernel helpers/macros such as `BIT`, `BIT_ULL`, `GENMASK_ULL`, `FIELD_PREP`, `SZ_*`, `U32_MAX`, `dma_addr_t`, `spinlock_t`, and `static_assert`.

## Integration points
- `gaudi2_coresight.c` consumes the TPC/decoder/HBM/EDMA/HMMU/XBAR enums and capability masks from this header to build per-unit tables and to mask disabled units at init time.
- Any Gaudi2 engine-management code that needs queue IDs, DMA block arrays, IRQ numbering, or capability state reads the declarations and enums here.
- User mapping and event-processing paths integrate through `struct gaudi2_device`, which is the per-device payload hung off the generic `hl_device`.

## Risks
- Array-index coupling is high: if enum ordering changes without corresponding table updates elsewhere, wrong blocks will be programmed silently.
- Capability masks are densely packed and split across shared and per-engine fields; misuse can cause logic to treat unavailable hardware as active or vice versa.
- Memory-map constants and address-window definitions are hard-coded and broadly reused, so stale values would have wide blast radius across MMU, trace, and user mapping logic.
- The header exposes a large private surface area; changes can create subtle ABI-like breakage between Gaudi2 source files even though it is not a public interface.

## Test/build signals
- Build-time signals are strong in this file: the `#error` on invalid `GAUDI2_MAX_PENDING_CS` and the IRQ `static_assert` catch invalid compile-time configurations.
- There are no runtime tests in the header, but the declarations here directly influence whether dependent sources compile and whether table sizes match enum bounds.
- The presence of firmware filenames, address-space bounds, and queue counts suggests integration testing usually happens indirectly through bring-up, queue tests (`gaudi2_queues_test_info`), and subsystem initialization paths rather than through unit tests.
