# Research: sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_47006ae34756_0001: lines 1-7350
- chunk_b80ed780357b_0002: lines 7351-12008

## Synthesized Findings

### chunk_47006ae34756_0001 lines 1-7350

# Chunk Research: chunk_47006ae34756_0001

Source path: `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2.c`
Line range: 1-7350

## Scope and Purpose

This chunk is the front half of the Gaudi2 ASIC implementation file for the HabanaLabs accelerator driver. It defines most of the static topology, event, register-base, queue, ARC, decoder, MMU, RAZWI, and error-description tables, then implements the early software/hardware lifecycle through PCI setup, firmware/CPU queue bring-up, binning, MMU initialization, QMAN/engine initialization, MSI-X setup, reset/fini paths, queue enable checks, command-submission address validation, heartbeat delivery, and the beginning of KDMA/test-queue helpers.

The chunk ends inside `gaudi2_qman_set_test_mode()`, so the queue self-test flow that calls this helper is only partially visible here.

## APIs and Entry Points

Externally visible or cross-file APIs in this range include:

- `gaudi2_iterate_tpcs()`: iterates enabled TPCs using `asic_prop.tpc_enabled_mask`, including the PCI TPC special case, and calls an `iterate_module_ctx` callback.
- `gaudi2_is_hmmu_enabled()`: reports whether a specific dcore/HMMU capability bit is initialized.
- Exported data arrays such as `gaudi2_engine_id_str`, `gaudi2_queue_id_str`, `gaudi2_qm_blocks_bases`, `gaudi2_dma_core_blocks_bases`, `gaudi2_mme_acc_blocks_bases`, `gaudi2_rot_blocks_bases`, and `edma_stream_base`.

The main ASIC lifecycle functions implemented in this chunk are static but are intended to be wired into the Gaudi2 `hl_asic_funcs` table later in the file:

- Property/setup: `gaudi2_set_fixed_properties()`, `gaudi2_set_dram_properties()`, `gaudi2_set_binning_masks()`, `gaudi2_set_pci_memory_regions()`.
- Lifecycle: `gaudi2_early_init()`, `gaudi2_early_fini()`, `gaudi2_sw_init()`, `gaudi2_sw_fini()`, `gaudi2_late_init()`, `gaudi2_late_fini()`, `gaudi2_hw_init()`, `gaudi2_hw_fini()`, `gaudi2_suspend()`, `gaudi2_resume()`.
- Interrupts and queues: `gaudi2_enable_msix()`, `gaudi2_disable_msix()`, `gaudi2_ring_doorbell()`, `gaudi2_pqe_write()`, `gaudi2_send_cpu_message()`, `gaudi2_cs_parser()`.
- MMU: `gaudi2_mmu_init()`, `gaudi2_mmu_invalidate_cache()`, `gaudi2_mmu_invalidate_cache_range()`.
- Engine control: `gaudi2_set_engines()`, plus TPC/MME/EDMA stall/resume and ARC run/halt helpers.
- DMA allocation wrappers: `gaudi2_dma_alloc_coherent()`, `gaudi2_dma_free_coherent()`, `gaudi2_dma_pool_zalloc()`, `gaudi2_dma_pool_free()`, `gaudi2_cpu_accessible_dma_pool_alloc()`, `gaudi2_cpu_accessible_dma_pool_free()`.
- Internal memory helpers visible by prototype but completed later: `gaudi2_memset_device_memory()`, `gaudi2_mmu_scramble_addr()`, and `gaudi2_mmu_descramble_addr()`.

## Static Data and Maps

Lines 1-2566 are dominated by constants, hardware masks, descriptors, and lookup tables. Important maps include:

- RAZWI initiator descriptors for common engines and MME sub-initiators, keyed by AXUSER coordinates, router base, engine id, and printable engine name.
- Binning and cluster maps: HBM/HIF masks, EDMA-to-HBM cluster mapping, XBAR-edge-to-HBM cluster mapping, and full masks for TPC/HIF/decoder presence.
- Queue/event maps: `gaudi2_qman_async_event_id`, `gaudi2_dma_core_async_event_id`, queue-id-to-engine-id, queue-id-to-QMAN-base, queue-id-to-ARC-id, TPC-id-to-queue-id, rotator-id-to-queue-id, and engine-id-to-local-id arrays.
- Register-base maps for ARCs, ARC DCCM, QMANs, DMA cores, MME ACCs, TPC CFG/EML CFG blocks, and rotators.
- Error/cause strings for QMAN, ARC, CPU, decoder, rotator, TPC, MME, DMA/KDMA core, PMMU/HIF fatal, AXI drain, PCIe address decode, HBM, SM, and MMU SPI/SEI interrupts.
- Special-block iterator configuration: `gaudi2_special_blocks`, block types to skip, and PSOC/CPU block ranges skipped for security/global-error iteration.
- Decoder MSI-X names and router-id tables for RAZWI source interpretation.

These tables are a dependency hub for later interrupt decoding, RAZWI reporting, engine init, queue routing, capability checks, and state dump code outside this chunk.

## Control Flow

Initialization starts by setting fixed device properties. `gaudi2_set_fixed_properties()` allocates `hw_queues_props`, marks hardware and CPU queues, configures SRAM/DRAM/host virtual address ranges, PMMU/DMMU page-table geometry, reserved VA ranges, CQ/SOB/MON bases, interrupt IDs, supported features, and default card metadata. It calls `set_dram_properties()` early because HMMU page-table placement is needed before firmware CPUCP info is available.

Binning is split by resource. DRAM binning adjusts functional HBM count and DRAM page size; EDMA and XBAR-edge binning mark faulty DRAM clusters; TPC binning validates at most one cluster-binned TPC and bins substitute TPC queues; decoder binning disables the PCIe VDEC1 substitute path when needed. After CPUCP handshake, `gaudi2_cpucp_info_get()` overwrites user/default masks with firmware-reported masks, recomputes DRAM properties, applies binning masks, and stores max power.

Early init validates PCI BAR sizes, decides whether iATU is handled by firmware or driver, initializes PCI, reads preboot status, and resets dirty hardware before continuing. Software init allocates `struct gaudi2_device`, builds the valid hardware-event list, seeds MME LFSR values, creates the small DMA pool, allocates CPU-accessible DMA memory with ARC address-extension constraints, creates a gen_pool, allocates the virtual MSI-X doorbell page, initializes user-mapped blocks and user interrupt descriptors, configures special-block iteration, and allocates queue-test messages.

Hardware init marks `mmHW_STATE` dirty, maps the HBM BAR to DRAM, initializes firmware/CPU components, KDMA, CPU queues, CPUCP info, PMMU/HMMUs, PDMA/EDMA/QMANs, sync manager, TPCs, MMEs, rotators, decoders, timestamp, coresight, and MSI-X. Failure after coresight/MSI-X setup disables QMANs and timestamp.

Late init enables PCI access through firmware, fetches PSOC frequency, clears HMMU page tables in HBM with KDMA, derives active ARC masks from initialized queues and NIC/TPC capabilities, scrubs enabled ARC DCCM regions, and initializes security protection. Late fini releases hwmon resources.

Reset/fini control first halts/stalls engines unless reset is firmware-only or CPLD shutdown. Hard reset disables MSI-X and either asks firmware to reset or writes PSOC reset registers. Soft reset can be firmware-driven or driver-driven; the driver path installs temporary range registers to block engine/QMAN/SM access and triggers `mmPSOC_RESET_CONF_SOFT_RST`. After reset it waits for preboot readiness or BTM indication, then clears capability masks so later init paths reconfigure the affected hardware.

Queue submission paths validate whether a queue is initialized, write doorbells either to QMAN PI registers or CPU queue PI plus GIC host PI update, and copy PQEs as two 64-bit words. CPU messages short-circuit successfully if CPU queues are unavailable; otherwise they route through `hl_fw_send_cpu_message()`.

The visible KDMA helper path arms a sync-manager CQ monitor, programs KDMA source/destination/completion registers, commits a linear DMA or memset operation, polls the reserved KDMA completion CQ entry, halts KDMA on timeout, and advances the CQ consumer index.

## State and Side Effects

Major state initialized or mutated in this chunk includes:

- `hdev->asic_prop`: queue properties, memory ranges, MMU layouts, binning masks, capability defaults, interrupt IDs, reserved SOB/MON/CQ ranges, power/card info, decoder/TPC/EDMA/HMMU enabled masks, special-block configs, and PCI region metadata.
- `hdev->asic_specific`: allocated as `struct gaudi2_device`, then populated with hardware event IDs, LFSR seeds, CPUCP callback, DMA/doorbell state, scratchpad bus address, current DRAM BAR address, and capability masks.
- Capability masks: `hw_cap_initialized`, `tpc_hw_cap_initialized`, `dec_hw_cap_initialized`, `nic_hw_cap_initialized`, `active_hw_arc`, `active_tpc_arc`, and `active_nic_arc`.
- Firmware loader state: preload status registers, firmware image names, dynamic CPU register defaults, boot timeouts, CPU queue addresses, and CPU app security status snapshots.
- DMA resources: `hdev->dma_pool`, `hdev->cpu_accessible_dma_mem`, `hdev->cpu_accessible_dma_address`, `hdev->cpu_accessible_dma_pool`, virtual MSI-X doorbell allocation, and per-test-queue DMA messages.
- Interrupt resources: PCI MSI-X vectors, completion/event/user/TPC/unexpected/decoder/EQ-error IRQ registrations, affinity hints, and user interrupt descriptors.
- Device registers: extensive writes through `WREG32`, `RMWREG32`, and `RMWREG32_SHIFTED` configure iATU, PMMU/HMMU, QMAN PQ/CP/PQC/global registers, DMA cores, sync manager, decoder bridge control, MME ACC, TPC config, timestamp, reset, ARC halt/run, and engine stalls.

## Dependencies

This chunk depends on Gaudi2 private headers and generated hardware register maps: `gaudi2P.h`, `gaudi2_masks.h`, `gaudi2_special_blocks.h`, MMU headers, packet definitions, register maps, async event maps, and ARC common packets.

It calls many common HabanaLabs driver helpers and kernel APIs, including PCI BAR/iATU helpers, firmware/preboot/CPUCP messaging, DMA coherent and DMA pool allocation, gen_pool APIs, MSI-X and IRQ APIs, hwmon release, Coresight init, security init, polling helpers, CQ pointer helpers, MMU memory-range helpers, and register access macros.

Correct behavior also depends on constants and structures defined outside this chunk: `struct gaudi2_device`, `gaudi2_irq_map_table`, `gaudi2_mme_ctrl_lo_blocks_bases`, queue/engine/CPU/HW capability enums, reserved SOB/MON/CQ IDs, firmware component flags, and MMU operation flags.

## Risks and Edge Cases

Binning and mask arithmetic are sensitive to table sizes and enum ordering. Many arrays use designated indices keyed by hardware enum values, and queue/engine capability checks assume groups of four queues per QMAN. A new queue, engine, TPC, decoder, ARC, or NIC enum must be reflected across several tables or queue enable, interrupt routing, and reset paths can silently disagree.

DRAM/MMU configuration is tightly coupled to Gaudi2 hardware workarounds. The DRAM page size is scaled by `GAUDI2_COMPENSATE_TLB_PAGE_SIZE_FACTOR`, HMMU page tables are reserved inside HBM, and DMMU invalidation range addresses are scrambled by a helper defined later. Incorrect page-size or scramble assumptions can invalidate the wrong range or place page tables over firmware/NIC scratchpad regions.

Reset behavior has several firmware-state corner cases. The hard-reset path handles preboot-only, Linux/bootfit, firmware-driven reset, driver-driven reset, heartbeat reset, dirty hardware, and PLDM-specific timeout scaling. A wrong `fw_components`, `hard_reset_done_by_fw`, or CPU initialized decision can send reset commands to firmware that is not able to respond.

Interrupt setup has many cleanup labels. One visible issue candidate is that the `free_event_irq` error path in `gaudi2_enable_msix()` frees the event queue IRQ using `cq` instead of `&hdev->event_queue`, while normal teardown uses `&hdev->event_queue`. This should be checked against later patches or local history before treating it as an active bug.

`gaudi2_validate_cb_address()` allows host physical addresses only when PMMU is not initialized and either there is no PCI device or no IOMMU mapping. This is a narrow fallback path; address validation behavior changes once PMMU or IOMMU state changes.

Several helpers assume initialized capability masks before touching hardware. For example, QMAN stop/stall/disable loops skip by capability bits; if a capability bit is stale after reset, a live block may be missed or an isolated/binned block may be accessed.

PLDM mode changes timeouts substantially and limits ASID initialization to eight entries. This is intentional for simulation but means PLDM behavior is not equivalent to real hardware.

## Unresolved Cross-Chunk References

- `gaudi2_qman_set_test_mode()` starts at line 7342 and is cut off at line 7350. The restore path and all callers in the queue-test logic are in the next chunk.
- `gaudi2_memset_device_memory()` is declared and called for MMU page-table clearing, but its implementation appears later in the file.
- `gaudi2_mmu_scramble_addr()` and `gaudi2_mmu_descramble_addr()` are declared here; range invalidation uses the scramble helper in this chunk, while both implementations and later users are outside this range.
- The final `gaudi2_funcs` wiring that exposes these static helpers through `hdev->asic_funcs` is outside this chunk.
- Interrupt/error handling tables are defined here, but many consumers that decode events, RAZWI, MMU faults, global errors, idle state, and state dumps appear in later chunks.
- NIC initialization is not visible here; this chunk only stops/disables/resets NIC QMAN capability state and respects `nic_ports_mask`/`nic_hw_cap_initialized`.
- Several helper references are defined elsewhere in the driver: security range-register programming, Coresight, firmware CPUCP protocol, queue-test submission, idle-status helpers, state-dump specs, and device memory access.


### chunk_b80ed780357b_0002 lines 7351-12008

# Chunk Research: chunk_b80ed780357b_0002

Source: `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2.c`
Line range: 7351-12008

## Scope

This chunk covers the back half of the Gaudi2 ASIC implementation file. It starts at the tail of queue test-mode setup and includes queue self-test helpers, device-idle inspection, post-reset late initialization, ASID/MMU preparation, event queue handling for most firmware and hardware events, RAZWI/page-fault reporting, EDMA-based memory scrubbing, user register restoration, debugfs DMA reads, per-context internal command-buffer setup, signal/wait command-buffer generation, address scrambling, block mmap support, MMU error acknowledgement, state-dump stubs, and the final `hl_asic_funcs` dispatch table wiring.

The range ends with `gaudi2_set_asic_funcs()`. Many constants, register base arrays, event tables, string tables, queue maps, and helper prototypes used here are declared earlier in the same file or in generated Gaudi2 register headers.

## APIs And Entry Points

Driver-facing functions and function-table entries defined in this chunk include:

- `gaudi2_test_queues()`: ASIC queue self-test hook.
- `gaudi2_is_device_idle()`: aggregate engine-idle query hook.
- `gaudi2_compute_reset_late_init()`: post-compute-reset late initialization hook.
- `gaudi2_hw_queues_lock()` / `gaudi2_hw_queues_unlock()`: hardware queue lock hooks.
- `gaudi2_get_pci_id()`, `gaudi2_get_eeprom_data()`, `gaudi2_update_eq_ci()`, `gaudi2_get_events_stat()`: small device/firmware/event queue accessors.
- `gaudi2_handle_eqe()`: central event queue entry dispatcher.
- `gaudi2_scrub_device_mem()` and `gaudi2_scrub_device_dram()`: memory scrub hooks.
- `gaudi2_debugfs_read_dma()`: debugfs device-memory read helper using KDMA.
- `gaudi2_ctx_init()` / `gaudi2_ctx_fini()` and `gaudi2_pre_schedule_cs()`: context and command-submission preparation hooks.
- `gaudi2_gen_signal_cb()` / `gaudi2_gen_wait_cb()`: generated signal/wait command-buffer hooks.
- `gaudi2_reset_sob()`, `gaudi2_reset_sob_group()`, `gaudi2_get_device_time()`: sync/time hooks.
- `gaudi2_mmu_scramble_addr()` / `gaudi2_mmu_descramble_addr()`: HBM DMMU address transform hooks.
- `gaudi2_get_dec_base_addr()`, `gaudi2_get_hw_block_id()`, `gaudi2_block_mmap()`: decoder and user-mapped block helpers.
- `gaudi2_enable_events_from_fw()`, `gaudi2_ack_mmu_page_fault_or_access_error()`, `gaudi2_get_msi_info()`, `gaudi2_map_pll_idx_to_fw_idx()`, `gaudi2_mmu_get_real_page_size()`, `gaudi2_send_device_activity()`, `gaudi2_read_pte()`, `gaudi2_write_pte()`.
- `gaudi2_init_blocks()`: non-static helper for initializing duplicated block instances from a `dup_block_ctx`.
- `gaudi2_set_asic_funcs()`: installs the chunk-local `gaudi2_funcs` table into `hdev->asic_funcs`.

Several entries are intentional stubs or unimplemented feature hooks: `gaudi2_context_switch()`, `gaudi2_restore_phase_topology()`, collective wait hooks, state dump helper callbacks, `gaudi2_get_sob_addr()`, `gaudi2_get_stream_master_qid_arr()`, `gaudi2_get_monitor_dump()`, and `gaudi2_get_queue_id_for_cq()`.

## Queue Self-Test And Reset Late Init

The queue test path uses one user SOB per hardware queue. `gaudi2_test_queue_hw_queue_id_to_sob_id()` maps a queue id to a SOB id by offsetting from `hdev->asic_prop.first_available_user_sob[0]`. `gaudi2_test_queue_clear()` zeroes that SOB. `gaudi2_test_queue_send_msg_short()` builds a `PACKET_MSG_SHORT` in a preallocated per-queue DMA buffer, targeting the SOB object address, and submits it with `hl_hw_queue_send_cb_no_cmpl()`. `gaudi2_test_queue_wait_completion()` polls the SOB until it equals the expected value, with a longer timeout under PLDM.

`gaudi2_test_queues()` iterates all queues from `GAUDI2_QUEUE_ID_PDMA_0_0` up to but not including `GAUDI2_QUEUE_ID_CPU_PQ`, skips disabled queues and EDMA queues, enables test mode, clears the SOB, submits the message-short packet, separately tests the CPU queue through `gaudi2_test_cpu_queue()`, then polls every tested queue and clears/disables test mode. A failure while submitting or polling jumps to `done`; if the failure occurs before the cleanup loop reaches a queue, test mode can remain enabled for already-prepared queues until later reset/reinit paths.

`gaudi2_compute_reset_late_init()` reinitializes ARC state, scrubs ARC DCCM, reinitializes security, and unmasks firmware interrupts using `hl_fw_unmask_irq_arr()` over `gaudi2->hw_events`.

## Engine Idle Inspection

The idle API is implemented as one helper per engine family:

- `gaudi2_get_edma_idle_status()` scans enabled EDMA instances using `prop->edma_enabled_mask`, reads DMA core status plus QMAN status, and marks non-idle engines in `mask_arr`.
- `gaudi2_get_pdma_idle_status()` checks both PDMAs similarly.
- `gaudi2_get_nic_idle_status()` checks NIC QMANs only for ports in `hdev->nic_ports_mask`; it accounts for two QMANs per NIC macro by adjusting offset every odd/even index.
- `gaudi2_get_mme_idle_status()` checks MME QMAN status and MME architecture status per dcore.
- `gaudi2_get_tpc_idle_status()` delegates per-TPC work to `gaudi2_iterate_tpcs()` and `gaudi2_is_tpc_engine_idle()`, with special engine-id handling for the extra DCORE0 TPC6.
- `gaudi2_get_decoder_idle_status()` checks dcore decoders and shared PCIe decoders according to `prop->decoder_enabled_mask`.
- `gaudi2_get_rotator_idle_status()` checks both rotators.

Each helper optionally appends formatted register state into `struct engines_data`, uses `RREG32()` to inspect register state, combines the result into a boolean, and sets a bit in the supplied engine mask for non-idle engines. `mask_len` is accepted but not used, so correctness depends on callers passing a large enough mask for all Gaudi2 engine ids.

## MMU And ASID Preparation

`gaudi2_mmu_prepare()` is the context ASID setup entry point. It rejects ASIDs outside `DCORE0_HMMU0_STLB_ASID_ASID_MASK`, returns early when MMU capabilities are not initialized, then configures shared blocks, TPCs, and dcore-local blocks.

Shared setup in `gaudi2_mmu_shared_prepare()` writes read/write ASID and clears MMU-bypass bits for PDMAs, rotator QMAN/completion/descriptor paths, shared PCIe decoders, ARC farm duplicate engines, and ARC cores. `gaudi2_arc_mmu_prepare_all()` either asks firmware to set boot-CPU engine core ASID when `FW_TYPE_BOOT_CPU` is present or directly programs scheduler ARC and queue-owner ARC region config registers.

Dcore setup in `gaudi2_mmu_dcore_prepare()` configures enabled EDMAs, sync manager ASIDs, MME control/SBTE/WB/QM paths, and dcore-local decoders. TPC setup is done by `gaudi2_tpc_mmu_prepare()` through `gaudi2_iterate_tpcs()`. The code deliberately disables MMU bypass for user-context accesses and writes both read and write ASID fields.

The chunk also provides `gaudi2_mmu_scramble_addr()` and `gaudi2_mmu_descramble_addr()` for the non-power-of-two HBM address layout. For addresses inside the DRAM/VA HBM range, it maps functional-HBM-sized chunks into 64 MB DMMU pages using `prop->num_functional_hbms`; addresses outside that range pass through unchanged.

`gaudi2_mmu_get_real_page_size()` enforces host mappings to be aligned to the MMU page size. For DRAM mappings, it accepts the ASIC DRAM page size when the DRAM page size divides the requested size and is not larger than the MMU page size, letting the scramble logic bridge the DRAM-page and MMU-page mismatch.

## Event Printing, Classification, And Dispatch

`gaudi2_handle_eqe()` is the central event queue dispatcher. It extracts the event type from `eq_entry->hdr.ctl`, bounds-checks it against `GAUDI2_EVENT_SIZE`, increments both per-run and aggregate stats, then dispatches by event range. It accumulates an `event_mask`, `reset_flags`, `reset_required`, `is_critical`, and an `error_count`.

Major event families handled in this chunk:

- ECC events: `gaudi2_handle_ecc_event()` prints address/syndrome/wrapper and optionally block id when firmware is at least 1.12.0; critical ECC drives reset.
- QMAN events: `gaudi2_handle_qman_err()` maps event id to QMAN base and queue id, calls `gaudi2_handle_qman_err_generic()`, handles EDMA QM SEI for selected HDMA events, and checks global errors.
- AXI/SEI/module events: helper functions handle QM SEI, ARC farm SEI, CPU SEI, rotator, TPC, decoder, MME control, MME WAP, MME SBTE, KDMA/DMA core, sync manager, HIF/PIF fatal, PCIe address decoder, PCIe P2P/MSI-X denial, PCIe and PSOC drain, HBM SEI/SPI/CATTRIP, and ARC DCCM-full events.
- MMU events: `gaudi2_handle_mmu_spi_sei_err()` maps HMMU/PMMU event ids to MMU bases, decodes SPI SEI causes, and calls page/access fault handlers.
- Informational/periodic events: `is_info_event()` suppresses generic error printing for clock envelope, NIC status, ARC power, CPU CPLD cause, and heartbeat events.
- Reset and notifier flow: user-engine errors call `hl_capture_engine_err()` with `event_id_to_engine_id()`. Non-message events are unmasked with `hl_fw_unmask_irq()`. Nonzero notifier masks are sent with `hl_notifier_event_send_all()`. Reset-required events can call `hl_device_cond_reset()` after optional `hl_handle_critical_hw_err()` escalation and debugfs access-history dump.

`gaudi2_print_event()` centralizes event-name lookup through `gaudi2_irq_map_table` and supports ratelimited logging. Many handlers use string tables declared before this chunk to translate bit positions into readable causes.

## RAZWI And Fault Reporting

The RAZWI path has two sources: module/router range-register hits and PSOC RAZWI interrupts.

For module events, `gaudi2_ack_module_razwi_event_handler()` maps a `razwi_event_sources` value and module/submodule index to HBW and LBW router master-interface registers. It accounts for TPC and decoder binning by remapping a binned index to the extra TPC6 or PCIe decoder id. EDMA RAZWI is special because it uses SFT master-interface bases. The handler reads HBW/LBW read/write `RAZWI_HAPPENED` bits, prints captured address and initiator coordinates through `gaudi2_razwi_rr_hbw_shared_printf_info()` or `gaudi2_razwi_rr_lbw_shared_printf_info()`, calls `hl_handle_razwi()`, and clears the happened bits.

`gaudi2_check_if_razwi_happened()` is a sweep helper that invokes the module RAZWI handler over enabled TPC, EDMA, NIC, decoder, all MME initiators, all PDMAs, and all rotators.

For PSOC RAZWI, `gaudi2_ack_psoc_razwi_event_handler()` reads `mmPSOC_GLOBAL_CONF_RAZWI_MASK_INFO`, prints mask and AXUSER fields, and calls `gaudi2_handle_psoc_razwi_happened()`. That function resolves AXUSER coordinates through `common_razwi_info` and, if needed, `mme_razwi_info`, then checks captured HBW/LBW read/write addresses under the matching router control bases and reports them via `hl_handle_razwi()`.

Page/access errors are handled by `gaudi2_handle_page_error()` and `gaudi2_handle_access_error()`. They check valid bits, reconstruct captured VA from high/low registers, descramble HMMU addresses, report the fault/access error, notify the core page-fault path for page errors, and clear the valid register. `gaudi2_ack_mmu_page_fault_or_access_error()` can sweep all initialized HMMUs and PMMU based on a capability mask.

## Memory Scrubbing And Register Restore

`gaudi2_memset_device_memory()` uses enabled EDMA QMANs to memset SRAM or DRAM ranges. It allocates an array of `packet_lin_dma` descriptors, stores descriptors in device DRAM at `prop->dram_user_base_address`, sets EDMA MMU bypass and write-completion SOB address/data, enables QMAN test mode, submits up to 2 GB chunks round-robin over enabled EDMA engines, and polls a SOB until the number of completions equals the number of submitted DMAs.

After completion or failure, it restores EDMA MMU bypass, clears write-completion registers, disables test mode, zeroes the descriptor area in HBM through `access_dev_mem()`, clears the SOB, and frees the descriptor array. `gaudi2_scrub_device_mem()` uses this for SRAM first, then DRAM via `gaudi2_scrub_device_dram()`, gated by `hdev->memory_scrub`.

Risks in this path include dependence on at least one enabled EDMA engine, use of user DRAM as temporary command-buffer storage, and broad QMAN test-mode manipulation. The loop that zeroes the descriptor area increments `i` by `sizeof(u64)` while comparing against `cb_len / sizeof(u64)`, which makes the iteration count unusual and may not cover the intended byte range if `cb_len` is interpreted as bytes.

`gaudi2_restore_user_sm_registers()` resets user-visible sync manager CQs, monitor status/config, and SOB objects across dcores using `gaudi2_memset_device_lbw()`, leaving protected monitor status initialized with the protection bit. `gaudi2_restore_user_qm_registers()` and `gaudi2_restore_nic_qm_registers()` clear QMAN fence counters and arbitration config for enabled user and NIC QMANs.

## Debugfs DMA Reads And Context Lifecycle

`gaudi2_debugfs_read_dma()` copies device memory into a host blob by acquiring the compute context, allocating a 2 MB coherent host buffer, reserving a host VA block in the ASIC MMU, mapping the host DMA address, invalidating MMU caches, programming KDMA to use the compute ASID, and sending KDMA transfers in 2 MB chunks. It restores KDMA MMU bypass/ASID, unmaps/unreserves the VA, frees the buffer, and drops the context. The lock discipline around `hdev->mmu_lock` is important: the map/invalidate and unmap/invalidate sequences are protected, while KDMA transfer runs outside the lock.

`gaudi2_internal_cb_pool_init()` allocates a coherent host pool for generated internal command buffers when PMMU is initialized, creates a `gen_pool`, reserves and maps a host VA range for the pool, and invalidates MMU cache. `gaudi2_internal_cb_pool_fini()` unmaps, unreserves, invalidates, destroys the pool, and frees coherent memory.

`gaudi2_ctx_init()` skips kernel ASID, prepares the MMU for user ASID, restores user/NIC registers depending on whether device release caused reset, initializes the internal CB pool, and maps a reserved virtual MSI-X doorbell page. `gaudi2_ctx_fini()` frees the pool and unmaps the virtual MSI-X doorbell for user contexts.

`gaudi2_pre_schedule_cs()` arms the reserved completion monitor/SOB for command submissions requiring completion. It derives a cyclic index from `cs->sequence` and `max_pending_cs`, sets the CQ shadow/ready payload, and calls `gaudi2_arm_cq_monitor()` with `cs->jobs_cnt` as the target SOB value.

## Generated Signal/Wait Command Buffers

`gaudi2_gen_signal_cb()` emits a `PACKET_MSG_SHORT` that increments a SOB. It sets opcode, EB according to the caller, MB, SOB base/address fields, and a value with increment and value fields set to one.

`gaudi2_gen_wait_cb()` emits a monitor-armed wait sequence into an internal CB: message-short packets program monitor payload low address, high address, and data to write a QMAN fence register; `gaudi2_add_arm_monitor_pkt()` arms the monitor against a SOB group/value/mask; then `gaudi2_add_fence_pkt()` emits a fence packet that waits for fence id 2 target value 1. `gaudi2_add_arm_monitor_pkt()` validates the SOB mask through `hl_gen_sob_mask()` before programming the monitor fields.

`gaudi2_reset_sob()` directly clears a SOB register and reinitializes its kref. `gaudi2_reset_sob_group()` is empty, so group reset semantics are either unsupported or handled elsewhere.

## Mapping, Firmware, MSI, And PTE Helpers

`gaudi2_get_dec_base_addr()` returns the command base for dcore decoders 0-7 or PCIe shared decoders 8-9. `gaudi2_get_hw_block_id()` maps a user block CFG address to an index in `gaudi2->mapped_blocks`; `gaudi2_block_mmap()` validates the block id and exact size, computes the PCI BAR physical address, sets I/O PFNMAP VMA flags, and remaps the full block with `remap_pfn_range()`.

`gaudi2_enable_events_from_fw()` writes the CPU interrupt registration event id into the firmware dynamic register when the CPU queue capability is initialized. `gaudi2_get_msi_info()` fills CPUCP MSI indices for the event queue and error queue. `gaudi2_map_pll_idx_to_fw_idx()` translates public Gaudi2 PLL ids into firmware PLL ids and returns `-EINVAL` for unknown ids.

`gaudi2_read_pte()` and `gaudi2_write_pte()` access page-table entries through the DRAM BAR relative to `gaudi2->dram_bar_cur_addr`, but become no-ops or return `U64_MAX` when a hard reset is pending.

`gaudi2_send_device_activity()` sends open/close activity to firmware only when CPU queue capability is initialized.

## State And Dependencies

Key state read or mutated in this chunk includes:

- `struct gaudi2_device`: `hw_cap_initialized`, queue test DMA info, hardware event tables/statistics, mapped user blocks, virtual MSI-X doorbell DMA address, DRAM BAR current address, and `hw_queues_lock`.
- `struct hl_device`: ASIC fixed properties, queue arrays, reset flags, firmware component/security state, clock throttling state, notifier/reset settings, MMU lock, internal CB pool fields, memory scrub settings, NIC ports mask, binning masks, and PCI BAR/device fields.
- Per-context state: `ctx->asid`, reserved VA mappings, PMMU mappings, and virtual MSI-X doorbell mapping.
- Hardware state: SOB/monitor/CQ registers, QMAN registers, MMU fault registers, router RAZWI registers, EDMA/KDMA configuration, HBM SEI data, timestamp counters, and firmware communication dynamic registers.

Major dependencies outside this chunk include generated Gaudi2 register definitions, `gaudi2_irq_map_table`, event and engine id enums, queue-id-to-base and queue-id-to-engine/ARC maps, RAZWI router tables, error-cause string tables, `gaudi2_iterate_tpcs()`, `gaudi2_is_queue_enabled()`, `gaudi2_qman_set_test_mode()`, `gaudi2_memset_device_lbw()`, `gaudi2_send_job_to_kdma()`, `gaudi2_kdma_set_mmbp_asid()`, `gaudi2_arm_cq_monitor()`, firmware helpers under `hl_fw_*`, MMU helpers under `hl_mmu_*`, notifier/reset helpers, and core DMA/coherent allocation helpers.

## Risks And Invariants

- Event id ranges are encoded with many range cases and arithmetic index derivations. Correctness depends on enum ordering matching hardware/FW event layout.
- Several error handlers report and clear hardware status registers directly. Missing a clear or clearing the wrong register can cause repeated interrupts or lost diagnostics.
- `event_id_to_engine_id()` returns `U16_MAX` on unmapped events; `gaudi2_handle_eqe()` still passes that value to `hl_capture_engine_err()` for user-engine errors.
- The idle helpers cast `u64 *mask_arr` to `unsigned long *` and ignore `mask_len`, so callers must provide a compatible, sufficiently large bitmap.
- RAZWI engine resolution depends on static AXUSER/router tables and binning remaps outside this chunk; stale tables would misattribute faults.
- MMU preparation assumes all programmed blocks share the same user ASID model and that disabled/binned engines are filtered by capability masks.
- Memory scrub uses EDMA QMANs and a shared SOB in test mode; failures before cleanup can leave hardware state for reset/recovery code to repair.
- Context initialization has a strict cleanup order: internal CB pool mapping must be torn down if virtual MSI-X doorbell mapping fails, and finalization assumes initialization completed far enough for both fini operations to be valid.
- Several hooks are stubs returning success, unsupported, or invalid values; users of collective waits, state dump, SOB address lookup, and CQ-to-queue mapping must tolerate missing Gaudi2 implementation here.

## Unresolved Cross-Chunk References

- The first line of this chunk is the tail of `gaudi2_qman_set_test_mode()`, whose full control flow starts before line 7351.
- `gaudi2_funcs` references many functions implemented before this chunk, including early/late init/fini, firmware loading setup, PCI BAR/iATU setup, DMA allocation, command parser, reset/halt/suspend/resume paths, Coresight, MMU cache invalidation, CPU messaging, protection-bit reporting, DRAM BAR setup, and engine-control/binning/property helpers.
- Error-cause arrays and RAZWI lookup arrays used by event handlers are declared earlier in `gaudi2.c`; this chunk only consumes them.
- Register macros such as `mmDCORE0_*`, field masks, queue ids, engine ids, and event ids come from Gaudi2 headers and generated register files.
- Core callbacks such as `hl_handle_razwi()`, `hl_handle_page_fault()`, `hl_device_cond_reset()`, `hl_capture_engine_err()`, `hl_notifier_event_send_all()`, and MMU/FW helper APIs are defined outside this source file.

