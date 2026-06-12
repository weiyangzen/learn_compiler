# Research: sources/linux/drivers/accel/habanalabs/gaudi/gaudiP.h

## Purpose

This private Gaudi ASIC header centralizes platform constants, memory layout rules, capability bitmasks, queue/topology sizing, address translation helpers, and the ASIC-specific driver state carried through `struct gaudi_device`. It is the local contract used by Gaudi implementation files, including coresight support, to translate generic HabanaLabs driver flows into Gaudi-specific queue counts, MMIO offsets, resource reservations, and function entry points.

## Important APIs/Data Structures

- `struct gaudi_device` is the main ASIC-private extension behind `hdev->asic_specific`. It stores the CPU-CP information callback, a queue-protection spinlock, per-internal-QMAN host/DMA backing memory, collective SOB state, HBM BAR tracking, event histograms, the `hw_cap_initialized` engine bitfield, and the MMU cache invalidation producer index.
- `struct gaudi_collective_properties` and `struct gaudi_hw_sob_group` model reserved synchronization-object groups used by collective execution. The design couples SOB groups to queue IDs and maintains per-stream current group/value cursors plus reserved monitor masks.
- `struct gaudi_internal_qman_info` describes host allocations used to back internal queue manager PQs: CPU pointer, DMA address, and allocation size.
- Capability macros such as `HW_CAP_MMU`, `HW_CAP_NIC_MASK`, and `HW_CAP_TPC_MASK` define the initialized-engine bitmap consumed by runtime code to gate feature use.
- Address manipulation helpers `GAUDI_CPU_PCI_MSB_ADDR`, `GAUDI_PCI_TO_CPU_ADDR`, and `GAUDI_CPU_TO_PCI_ADDR` encode the Gaudi-specific 50-bit PCI/CPU address extension scheme.
- Publicly declared Gaudi entry points are limited here to `gaudi_init_security`, `gaudi_ack_protection_bits_errors`, `gaudi_debug_coresight`, `gaudi_halt_coresight`, and `gaudi_mmu_prepare_reg`.

## Control Flow

This file contains almost no executable control flow; its role is to constrain and parameterize control flow elsewhere.

- Compile-time validation enforces invariants such as `GAUDI_MAX_PENDING_CS` shape and the reserved DRAM footprint staying below the 512 MB driver reservation ceiling.
- Runtime paths consume these constants to size queue arrays, derive MMIO register block offsets, reserve DRAM and SRAM subranges, and decide whether hardware engines are considered initialized.
- The capability bitmap in `struct gaudi_device` is the central runtime gate. Downstream code checks it before using blocks like MMU or NIC/TPC engines.

## Dependencies

- Pulls in the generic HabanaLabs driver core via `../common/habanalabs.h`.
- Depends on user/kernel interface headers such as `<uapi/drm/habanalabs_accel.h>` and `<linux/habanalabs/hl_boot_if.h>`.
- Imports Gaudi packet, register-contract, async-event, and firmware interface headers from `../include/gaudi/`.
- Many macros depend on generated register-base constants such as `mmDMA0_QM_BASE`, `mmSYNC_MNGR_*`, `DRAM_PHYS_BASE`, and related architecture definitions provided by the included Gaudi headers.

## Integration Points

- `gaudi_coresight.c` consumes `CORESIGHT_TIMEOUT_USEC`, `struct gaudi_device`, and the exported prototypes for debug control.
- MMU and address-management paths depend on the DRAM/SRAM and virtual-address-space constants, plus the address-translation helper macros.
- Queue-management and scheduler-adjacent code depend on the queue-count macros, QMAN lengths, engine counts, and `hw_queues_lock`.
- Collective execution uses the SOB-group structures and `NUM_SOB_GROUPS` sizing to reserve and recycle synchronization resources per stream.
- Event-handling paths aggregate device events through the fixed-size `events`, `events_stat`, and `events_stat_aggregate` arrays in `struct gaudi_device`.

## Risks

- The header is dense with hard-coded architectural constants. Any mismatch with the actual Gaudi register map or firmware contract will silently skew queue sizing, reserved-memory boundaries, or engine addressing across many call sites.
- `hw_cap_initialized` is a shared correctness gate. If initialization or reset paths fail to set or clear bits accurately, downstream code may touch unavailable engines or skip valid ones.
- The address-conversion macros mutate their argument in place. Callers must provide writable lvalues and understand the 50-bit extension semantics, or subtle address corruption can occur.
- Compile-time DRAM layout checks prevent only gross overlap. Runtime code still has to honor these boundaries when mapping or handing buffers to firmware/hardware.

## Test/Build Signals

- Build-time signals are strong here: the file uses preprocessor `#error` checks to reject invalid pending-CS sizing and oversized driver-reserved DRAM regions.
- Successful compilation also implicitly validates that all referenced Gaudi register-base macros and shared constants are available from the include graph.
- Runtime validation depends on consumers. For example, coresight code uses `hw_cap_initialized` and timeout constants defined here, so integration testing around device init, reset, MMU enablement, and debug flows is the main practical signal that these definitions match hardware behavior.
