# Research: sources/linux/drivers/accel/habanalabs/goya/goya.c

## Purpose
`goya.c` is the central ASIC implementation file for the HabanaLabs Goya accelerator. It defines fixed hardware properties, owns the device bring-up and teardown sequence, initializes MMU/queues/MSI-X/firmware plumbing, validates and patches command buffers, handles asynchronous events, and registers the full `hl_asic_funcs` vtable used by the common HabanaLabs driver core.

## Important APIs/data structures
- `struct goya_device`: ASIC-private runtime state stored in `hdev->asic_specific`. It tracks cached PLL settings, DDR BAR mapping state, per-event counters, initialized hardware capability bits, delayed frequency work, and whether kernel CPU/MMU mappings were installed.
- `struct asic_fixed_properties`: populated by `goya_set_fixed_properties()` with queue topology, SRAM/DRAM/MMU layout, address-space limits, interrupt indices, power defaults, and firmware-facing constants.
- `goya_funcs`: the `struct hl_asic_funcs` instance that binds Goya-specific implementations into the generic driver framework.
- Capability flags such as `HW_CAP_MMU`, `HW_CAP_DMA`, `HW_CAP_CPU_Q`, `HW_CAP_MSIX`, `HW_CAP_TPC`, `HW_CAP_MME`: these gate repeated initialization and teardown paths.
- Static lookup tables:
  - `goya_packet_sizes` and `validate_packet_id()` define the legal packet vocabulary for command-buffer parsing.
  - `goya_mmu_regs` enumerates registers whose ASID/security fields are rewritten on context initialization.
  - `goya_all_events` enumerates firmware/IRQ event IDs used when re-unmasking events after compute reset.

## Control flow
- Initialization lifecycle:
  - `goya_early_init()` allocates fixed queue properties, validates PCI BAR sizes, initializes PCI/iATU state, reads firmware preboot status, and resets dirty hardware before normal bring-up.
  - `goya_sw_init()` allocates `struct goya_device`, creates DMA pools, allocates the CPU-accessible DMA window, enables optional capabilities on `hdev`, and starts delayed-work state for automatic PLL downshifts.
  - `goya_hw_init()` marks the device dirty, initializes the embedded CPU/firmware path, applies the TPC MBIST workaround, writes golden registers, remaps BAR space to MMU tables, enables MMU/security/queues/timestamping/MSI-X, and flushes configuration with a read.
  - `goya_late_init()` clears MMU page-table memory, seeds the default DRAM page, installs kernel mappings for the device CPU, initializes CPU PQ/CQ/EQ, tests the CPU queue, fetches CP-CPU information, enables PCI access via firmware, and enables automatic low-frequency work.
- Teardown/reset lifecycle:
  - `goya_halt_engines()` stops external and internal queues, stalls engines, disables queues/timestamping, and either removes MMU mappings plus MSI-X or just synchronizes IRQs.
  - `goya_hw_fini()` issues hard or soft reset sequences through PSOC registers, waits for reset completion, and clears capability bits plus event statistics.
  - `goya_late_fini()`, `goya_sw_fini()`, and `goya_early_fini()` release delayed work, hwmon resources, DMA pools, coherent memory, ASIC-private state, and PCI bookkeeping.
- Queue and execution setup:
  - `goya_init_dma_qmans()`, `goya_init_mme_qmans()`, `goya_init_tpc_qmans()`, and `goya_init_cpu_queues()` program queue manager registers, completion routing, error reporting, and queue base addresses.
  - `goya_ring_doorbell()` maps a queue ID to its producer-index register and triggers the CPU queue via GIC when needed.
- MMU and context handling:
  - `goya_mmu_init()` programs hop0 page-table roots for every ASID, configures cache invalidation memory, disables a follower feature for performance reasons, invalidates caches, and enables the MMU block.
  - `goya_mmu_add_mappings_for_device_cpu()` maps firmware DRAM and the CPU-accessible DMA aperture into kernel VA space, then programs CPU interface ASID overrides.
  - `goya_ctx_init()` calls `goya_mmu_prepare()` for non-kernel ASIDs so queue/MME/TPC security-related registers use the context ASID.
- Command submission parsing:
  - `goya_cs_parser()` dispatches to `goya_parse_cb_no_ext_queue()`, `goya_parse_cb_mmu()`, or `goya_parse_cb_no_mmu()` depending on queue type and MMU state.
  - `goya_validate_cb()` walks the user CB packet-by-packet, rejects privileged packet types, validates WREG32 and DMA usage, calculates patched size, and reserves tail space for completion/MSI-X packets.
  - `goya_patch_cb()` and `goya_patch_dma_packet()` expand host DMA packets into scatter-gather aware linear DMA descriptors when MMU is disabled.
  - `goya_add_end_of_cb_packets()` appends two `PACKET_MSG_PROT` packets: one for CQ completion and one for MSI-X doorbell notification.
- Event handling:
  - `goya_handle_eqe()` decodes the event type from an EQ entry, updates per-boot and aggregate counters, logs or unmasks events, tracks thermal/power throttling windows, and may trigger device reset on fatal conditions.
  - Helper paths format event descriptions, print MMU/RAZWI diagnostics, and perform CPU-CP unmask requests.

## Dependencies
- Includes Goya register maps, masks, MMU headers, packet definitions, async-event definitions, and the shared HabanaLabs core header `../common/habanalabs.h`.
- Relies heavily on generic driver helpers such as `hl_pci_*`, `hl_fw_*`, `hl_mmu_*`, `hl_cb_*`, `hl_hw_queue_*`, `hl_pin_host_memory()`, `hl_dma_map_sgtable()`, `hl_device_reset()`, and `hl_poll_timeout()`.
- Uses Linux kernel subsystems for PCI, DMA pools, genalloc pools, IRQ management, workqueues, locking, endianness helpers, and memory-mapped I/O.
- References external Goya-specific functions declared in `goyaP.h` but implemented outside this file, notably `goya_init_security()` and `goya_ack_protection_bits_errors()`.

## Integration points
- Main integration boundary is `goya_set_asic_funcs()`, which makes this file the authoritative implementation of Goya behavior for the shared HabanaLabs framework.
- The file bridges generic CS/job submission into Goya packet semantics and queue hardware layout.
- Firmware interaction is pervasive: CPU boot, heartbeat, PLL changes, IRQ unmasking, PCI access enable/disable, and CP-CPU information retrieval all transit through `hl_fw_*` helpers.
- User-visible device health and error handling flow through EQ processing and event statistics exported via `goya_get_events_stat()`.
- Sysfs/hwmon integration is indirect here via `goya_add_device_attr()` and `hl_hwmon_release_resources()`.

## Risks
- The command parser is security-critical. Bugs in `goya_validate_cb()`, `goya_validate_wreg32()`, or DMA packet patching could allow illegal register writes or host-memory access patterns.
- The reset/bring-up path depends on exact register ordering, polling, and BAR remapping. Failures can strand the device in dirty or partially initialized states.
- Many branches depend on `hdev->pldm`, firmware security state, and MMU enablement; behavior differences across those modes increase maintenance risk.
- Several ASIC hooks are stubbed or minimally implemented in this file (`goya_scrub_device_mem()`, `goya_restore_phase_topology()`, state-dump helpers, block mmap helpers, DRAM scrubbing/properties, SOB helpers). They are explicit coverage gaps rather than complete feature implementations.
- Manual memory unmapping and partial-failure unwind logic in MMU mapping and CB parsing are subtle and error-prone.

## Test/build signals
- Strong compile-time configuration checks exist in the related header usage and constants this file consumes: queue counts, page sizes, and reserved address-space assumptions are baked into initialization logic.
- The file contains explicit runtime self-tests:
  - `goya_test_cpu_queue()` validates CPU queue communication.
  - `goya_test_queue()` and `goya_test_queues()` send fence packets through DMA queues.
- Numerous initialization stages fail fast with `-ENOMEM`, `-EINVAL`, `-EIO`, or `-ETIMEDOUT`, which provides clear probe/reset diagnostics.
- Build signals are kernel-driver oriented: this file expects PCI, IRQ, DMA, MMU, workqueue, and MMIO facilities, and it uses standard Linux device logging throughout.
- There are no standalone unit tests here; practical validation is probe/reset/queue-test success plus correct event handling on real hardware or an equivalent kernel test environment.
