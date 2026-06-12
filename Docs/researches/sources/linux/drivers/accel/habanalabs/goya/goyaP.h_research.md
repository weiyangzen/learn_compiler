# Research: sources/linux/drivers/accel/habanalabs/goya/goyaP.h

## Purpose
`goyaP.h` is the private Goya ASIC header used by the local Goya implementation files. It defines queue counts, timeouts, memory-map layout, virtual address regions, hardware capability flags, the ASIC-private `struct goya_device`, and the function prototypes that connect `goya.c`, `goya_coresight.c`, `goya_hwmgr.c`, and other Goya-specific compilation units.

## Important APIs/data structures
- Queue topology macros:
  - `NUMBER_OF_CMPLT_QUEUES`, `NUMBER_OF_EXT_HW_QUEUES`, `NUMBER_OF_CPU_HW_QUEUES`, `NUMBER_OF_INT_HW_QUEUES`, `NUMBER_OF_INTERRUPTS`.
  - These constants define the contract that `goya.c` later uses when allocating queue properties and IRQ vectors.
- Timeout/default macros:
  - `QMAN_FENCE_TIMEOUT_USEC`, `QMAN_STOP_TIMEOUT_USEC`, `CORESIGHT_TIMEOUT_USEC`, `GOYA_CPU_TIMEOUT_USEC`.
  - PLL and power defaults such as `PLL_HIGH_DEFAULT`, `MAX_POWER_DEFAULT`, `DC_POWER_DEFAULT`.
- Driver-reserved memory layout:
  - DRAM reservations for firmware image, MMU page tables, default page, and MMU cache-management page.
  - SRAM offsets for MME/TPC queue-manager regions and the boundary between driver-reserved SRAM and user SRAM.
- Virtual address-space definitions:
  - `VA_HOST_SPACE_*`, `VA_DDR_SPACE_*`, and `VA_CPU_ACCESSIBLE_MEM_ADDR`.
  - These constants define the MMU address plan consumed by `goya_set_fixed_properties()` and `goya_mmu_add_mappings_for_device_cpu()`.
- Capability flags:
  - `HW_CAP_PLL`, `HW_CAP_DDR_0`, `HW_CAP_DDR_1`, `HW_CAP_MME`, `HW_CAP_CPU`, `HW_CAP_DMA`, `HW_CAP_MSIX`, `HW_CAP_CPU_Q`, `HW_CAP_MMU`, `HW_CAP_TPC_MBIST`, `HW_CAP_GOLDEN`, `HW_CAP_TPC`.
- `struct goya_work_freq`:
  - Associates `struct hl_device` with a delayed work item for automatic PLL frequency management.
- `struct goya_device`:
  - Holds the private state for the ASIC instance: queue lock, delayed frequency worker, cached MME/TPC/IC clocks, current DDR BAR base, event counters, initialized capability bitmask, CPU-MMU mapping flag, and current PM/PLL policy state.
- Function prototype surface:
  - Initialization and teardown: `goya_set_fixed_properties()`, `goya_mmu_init()`, `goya_late_init()`, `goya_late_fini()`, `goya_suspend()`, `goya_resume()`.
  - Queue and execution helpers: `goya_ring_doorbell()`, `goya_pqe_write()`, `goya_context_switch()`, `goya_cs_parser()`, `goya_add_end_of_cb_packets()`.
  - Firmware, debug, telemetry, and hwmon hooks: `goya_send_cpu_message()`, `goya_send_heartbeat()`, `goya_debug_coresight()`, `goya_get_temperature()` and related sensor accessors, `goya_add_device_attr()`.

## Control flow
- This header does not execute logic directly, but it defines the structural contracts that drive the implementation:
  - Queue-count macros are consumed by fixed-property initialization and IRQ setup.
  - Memory-map macros are consumed by MMU/page-table initialization and by queue base placement in SRAM.
  - `struct goya_device` state fields are read and updated across initialization, event handling, and hw-management code.
  - Function prototypes partition the ASIC implementation across several files while keeping a shared private ABI.
- The compile-time `#error` blocks are important control guards:
  - Interrupt count must fit `GOYA_MSIX_ENTRIES`.
  - `GOYA_MAX_PENDING_CS` must satisfy the common-driver validation macro.
  - Reserved DRAM and SRAM regions must stay within hardware limits.
  - `HL_CPU_ACCESSIBLE_MEM_SIZE` must stay exactly 2 MB for the MMU mapping assumptions to hold.

## Dependencies
- Includes the userspace UAPI `uapi/drm/habanalabs_accel.h`, boot interface definitions, the shared HabanaLabs core header, and several Goya-specific packet, register-contract, async-event, and firmware interface headers.
- Depends on many types defined outside the header itself, including `struct hl_device`, `struct hl_ctx`, `struct hl_cs_parser`, `struct hl_eq_entry`, `struct hl_bd`, `struct sg_table`, `dma_addr_t`, and several enums from the shared driver.
- The macros assume register and layout constants from other Goya headers such as `GOYA_KMD_SRAM_RESERVED_SIZE_FROM_START`, `DRAM_PHYS_BASE`, `SRAM_BASE_ADDR`, and `GOYA_MSIX_ENTRIES`.

## Integration points
- Serves as the shared private contract across the Goya implementation files in this subset:
  - `goya.c` uses almost every memory, queue, timeout, and capability definition.
  - `goya_coresight.c` uses `CORESIGHT_TIMEOUT_USEC` and private function/type visibility from this header.
  - `goya_hwmgr.c` relies on `struct goya_device`, PM state enums, and PLL defaults.
- Also bridges the Goya-specific code to the generic HabanaLabs core by exposing the prototypes that later populate `struct hl_asic_funcs`.

## Risks
- This header encodes hardware layout assumptions directly as macros. A mismatch between these constants and actual silicon/firmware behavior would create deep runtime failures in MMU setup, queue placement, or IRQ routing.
- The compile-time guards protect only a subset of invariants. Other assumptions, like capability-bit semantics and BAR remapping expectations, are unchecked here.
- Because it is a private header, silent divergence between prototypes here and implementations in the `.c` files would create build or behavior regressions quickly.
- `struct goya_device` mixes synchronization state, event counters, frequency state, and BAR bookkeeping; changes to this struct propagate broadly across the driver.

## Test/build signals
- The strongest signals in this file are build-time:
  - Four `#error` checks enforce interrupt-count, pending-CS, SRAM/DRAM reservation, and CPU-accessible-memory assumptions.
- The presence of many hardware-layout macros indicates that successful builds alone are not sufficient; runtime probe and queue/MMU initialization are required to validate these constants against real hardware.
- The header exposes test-relevant entry points implemented elsewhere, including queue tests, heartbeat, CPU queue messaging, and hwmon interfaces.
- There are no test routines inside the header itself; its value is in constraining and documenting the contract that the implementation files must obey.
