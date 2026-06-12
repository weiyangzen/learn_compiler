# Research: sources/linux/drivers/accel/habanalabs/gaudi/gaudi.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_5c9a73351dd5_0001: lines 1-8622
- chunk_b4a020d7f8e4_0002: lines 8623-9236

## Synthesized Findings

### chunk_5c9a73351dd5_0001 lines 1-8622

# Chunk Research: chunk_5c9a73351dd5_0001

Source path: `sources/linux/drivers/accel/habanalabs/gaudi/gaudi.c`
Line range: 1-8622

## Scope

This chunk contains the bulk of the Gaudi ASIC driver implementation: static tables, fixed property setup, PCI/BAR/iATU handling, software and hardware initialization, firmware/CPU bring-up, QMAN/DMA/MME/TPC/NIC programming, command-buffer parsing and patching, MMU setup, reset/idle handling, event processing, context setup, and the beginning of sync-stream signal/wait command-buffer helpers. The file continues past the chunk; this chunk ends in the middle of `gaudi_get_fence_addr()`.

## APIs and Entry Points

- Driver lifecycle helpers implemented here include `gaudi_early_init()`, `gaudi_early_fini()`, `gaudi_sw_init()`, `gaudi_sw_fini()`, `gaudi_hw_init()`, `gaudi_hw_fini()`, `gaudi_late_init()`, `gaudi_late_fini()`, `gaudi_suspend()`, and `gaudi_resume()`.
- PCI and memory mapping APIs include `gaudi_pci_bars_map()`, `gaudi_set_hbm_bar_base()`, `gaudi_init_iatu()`, `gaudi_mmap()`, `gaudi_dma_alloc_coherent()`, `gaudi_dma_free_coherent()`, DMA-pool alloc/free wrappers, and CPU-accessible DMA-pool wrappers.
- Queue APIs include `gaudi_ring_doorbell()`, `gaudi_pqe_write()`, `gaudi_get_int_queue_base()`, `gaudi_test_queues()`, `gaudi_test_queue()`, `gaudi_test_cpu_queue()`, `gaudi_hw_queues_lock()`, and `gaudi_hw_queues_unlock()`.
- Command-submission parsing APIs include `gaudi_cs_parser()`, `gaudi_parse_cb_mmu()`, `gaudi_parse_cb_no_mmu()`, `gaudi_parse_cb_no_ext_queue()`, `gaudi_validate_cb()`, `gaudi_patch_cb()`, `gaudi_patch_dma_packet()`, and helpers for DMA packet validation and userptr pinning.
- MMU APIs include `gaudi_mmu_init()`, `gaudi_mmu_update_asid_hop0_addr()`, `gaudi_mmu_invalidate_cache()`, `gaudi_mmu_invalidate_cache_range()`, `gaudi_read_pte()`, `gaudi_write_pte()`, `gaudi_mmu_prepare_reg()`, and `gaudi_mmu_prepare()`.
- Event and diagnostic APIs include `gaudi_handle_eqe()`, `gaudi_get_events_stat()`, `gaudi_print_irq_info()`, RAZWI/MMU/ECC/QMAN/TPC/HBM decoding helpers, `gaudi_debugfs_read_dma()`, `gaudi_is_device_idle()`, `gaudi_get_eeprom_data()`, and `gaudi_get_monitor_dump()`.
- Context and sync-stream APIs include `gaudi_ctx_init()`, `gaudi_ctx_fini()`, `gaudi_collective_wait_create_jobs()`, `gaudi_collective_wait_init_cs()`, `gaudi_get_signal_cb_size()`, `gaudi_get_wait_cb_size()`, `gaudi_get_sob_addr()`, `gaudi_gen_signal_cb()`, monitor packet helpers, and the start of `gaudi_get_fence_addr()`.

## Static Data and Constants

- Firmware names are declared for boot FIT, Linux FIT, and TPC firmware. `MODULE_FIRMWARE()` exposes all three.
- Queue topology is encoded in `gaudi_queue_type[]`, `gaudi_dma_assignment[]`, `gaudi_cq_assignment[]`, `gaudi_queue_id_to_engine_id[]`, and `gaudi_stream_master[]`.
- Packet support is centralized in `gaudi_packet_sizes[]` and `validate_packet_id()`. User command buffers may contain selected packet IDs; privileged packet types are rejected during parsing.
- Error name tables include TPC interrupt causes, QMAN error causes, QMAN arbitration error causes, sync-manager names, SOB names, monitor names, and state-dump properties.
- `struct ecc_info_extract_params` is local to ECC extraction and carries block address, memory-wrapper count, and single/double error selection.

## Initialization Control Flow

- `gaudi_early_init()` calls `gaudi_set_fixed_properties()`, validates SRAM/CFG BAR sizes, records HBM BAR geometry, detects firmware-configured iATU, initializes PCI, reads preboot status, and forces a reset if `mmHW_STATE` is dirty.
- `gaudi_sw_init()` allocates `struct gaudi_device`, builds the valid event list from `gaudi_irq_map_table`, creates a small DMA pool, allocates CPU-accessible DMA memory, creates a gen_pool over it, allocates internal QMAN PQ memory, initializes `hw_queues_lock`, and enables advertised core capabilities on `hdev`.
- `gaudi_hw_init()` marks hardware dirty, maps the HBM BAR, initializes the embedded CPU, disables clock gating, initializes SRAM/HBM scramblers, writes golden registers, initializes MMU/security, programs PCI DMA/HBM DMA/MME/TPC/NIC QMANs, enables timestamps/MSI, and then initializes CPU queues.
- `gaudi_late_init()` performs CPUCP info retrieval, adjusts NIC availability on PCI cards, asks firmware to enable PCI access, scrubs memory, fetches PSOC frequency, clears MMU page-table memory, initializes TPC memory by loading and running TPC firmware, initializes collective sync resources, prepares ASID 1, and sets the PLL profile.
- Failure paths generally unwind only the resource level reached. Hardware init failure after MSI setup disables MSI and some QMANs; full cleanup/reset is delegated to broader driver flows outside this chunk.

## Shutdown, Reset, and Halt Flow

- `gaudi_halt_engines()` stops QMAN CPs, stalls DMA/TPC/MME engines, disables QMANs, disables timestamp, and disables MSI unless reset is firmware-driven.
- `gaudi_hw_fini()` supports only hard reset. Depending on firmware security and `hard_reset_done_by_fw`, reset is either requested from firmware or performed by writing PSOC reset configuration registers. It waits for reset completion via `mmPSOC_GLOBAL_CONF_BTM_FSM`, clears initialized hardware capability bits, resets event counters, and marks the device CPU as not halted.
- `gaudi_compute_reset_late_init()` returns `-EPERM`, documenting that Gaudi does not support compute reset late init.

## Firmware and CPU Interaction

- Firmware loader setup is split between dynamic and static loader paths. Static fields point at CPU boot/status/error/version registers; dynamic loader seeds register offsets that are later replaced by firmware descriptors.
- `gaudi_init_cpu()` programs CPU PCI MSB extension when security allows and calls common firmware CPU initialization.
- `gaudi_init_cpu_queues()` programs CPU PQ/EQ/CQ addresses and lengths, signals queue initialization, interrupts firmware through GIC or dynamic register offsets, polls for host-ready status, and refreshes firmware application boot status bits.
- `gaudi_send_cpu_message()`, `gaudi_send_heartbeat()`, `gaudi_get_eeprom_data()`, and `gaudi_get_monitor_dump()` are no-ops if CPU queues were not initialized.

## QMAN and Engine Programming

- Separate init helpers configure PCI DMA, HBM DMA, MME, TPC, and NIC QMANs. They program PQ bases/sizes/PI/CI, CP DMA offsets, sync-manager message bases, global error reporting, arbitration error reporting, watchdog timeout, trust/protection settings, and QMAN enable bits.
- PCI DMA queues map to external queues and completion queues; HBM DMA/MME/TPC/NIC queues use preallocated internal PQ memory.
- NIC initialization respects `hdev->nic_ports_mask`; disabled ports are skipped and not marked in `hw_cap_initialized`.
- Stop/disable helpers are split by engine class. Stop helpers set CP/PQF/CQF stop bits; disable helpers clear QMAN global config registers.
- `gaudi_ring_doorbell()` contains a large queue-id switch mapping every software queue ID to a hardware PI register, including CPU queue interrupt signaling. It rejects invalid or unavailable NIC/CPU queues.

## Command Buffer Parsing and Patching

- External queues are parsed. Internal queue submissions are not packet-parsed but their CB address must fall in SRAM, DRAM user range, or host PMMU range; NIC internal queues are additionally checked against initialized NIC capability bits.
- In MMU mode, user CBs are copied into a kernel CB, validated in-place, and extra completion/MSI packet space may be appended.
- Without MMU, DMA packets involving host memory cause user memory to be pinned and DMA mapped. DMA packets are patched into one or more `PACKET_LIN_DMA` descriptors according to the SG table, merging contiguous SG segments up to `DMA_MAX_TRANSFER_SIZE`.
- Privileged packets rejected from user CBs include `PACKET_MSG_PROT`, `PACKET_CP_DMA`, `PACKET_STOP`, and `PACKET_WREG_BULK`. `PACKET_LOAD_AND_EXE` is accepted only when its destination field does not request load-and-execute.
- `gaudi_add_end_of_cb_packets()` pads with NOPs up to the completion area, writes a protected completion message, and writes an MSI request packet.

## Memory, Scrubbing, and Debug DMA

- Coherent DMA addresses are shifted by `HOST_PHYS_BASE` before being exposed to device firmware/hardware; free paths subtract the same offset.
- `gaudi_alloc_cpu_accessible_dma_mem()` retries allocations until the whole CPU-accessible range has identical high address extension bits, because the embedded CPU uses a single extension register.
- `gaudi_scrub_device_mem()` waits for device idle, scrubs SRAM through `gaudi_memset_device_memory()`, and scrubs DRAM through direct DMA core memset operations across all DMA channels.
- `gaudi_debugfs_read_dma()` locks hardware queues, selects an idle PCI DMA engine, stops its QMAN CPs, temporarily enables DMA core protection bypass, transfers device memory to a 2 MiB host buffer in chunks, restores protection/configuration, and unlocks.

## MMU State

- Fixed properties define PMMU/HPMMU/DMMU address ranges, page sizes, hop shifts/masks, and page-table/cache-management regions.
- `gaudi_mmu_init()` configures each ASID hop0 physical address, sets cache-management base registers, invalidates caches, enables upstream MMU and SPI mask, writes hop configuration, initializes `gaudi->mmu_cache_inv_pi`, and marks `HW_CAP_MMU`.
- `gaudi_mmu_prepare()` writes ASID into non-secure properties and ARUSER/AWUSER registers for DMA, TPC, MME, NIC, and PSOC trace paths. NIC MMU properties are programmed only for initialized NICs.
- Range invalidation falls back to full invalidation because Gaudi has no range invalidation.

## Event and Error Handling

- `gaudi_handle_eqe()` is the central event dispatcher. It validates event type, increments per-reset and aggregate counters, classifies events, prints diagnostics, optionally extracts ECC/RAZWI/MMU/QMAN/TPC/HBM details, unmasks IRQs when recoverable, sends notifier events, and conditionally requests reset.
- Fatal/double ECC, GIC/AXI/L2/PLL, HBM SPI0, firmware alive, device reset request, packet queue out-of-sync, and selected RAZWI events route to reset handling.
- Correctable/single ECC, MMU page fault/write-permission, QMAN/core errors, TPC errors without QM-reset cause, bus-monitor/SPMU, NIC SEI, DMA_IF SEI, and clock-throttling events generally notify and unmask without immediate reset.
- QMAN error handling can capture undefined-opcode context by reading CQ configuration and last PQEs under the hardware queue lock when stop-on-error is enabled.
- RAZWI decoding maps MMU initiator IDs to engine names and engine IDs; DMA initiators need additional DMA core error-cause reads to disambiguate paired DMA engines.

## Collective and Sync-Stream State

- Collective-capable queues are identified by `get_collective_mode()`: external queues are masters; DMA5, TPC7, and NIC queues are slaves.
- `gaudi_collective_init()` initializes SOB groups, resets their hardware SOBs, maps per-stream collective SOB IDs into slave queue sync properties, and creates a master SOB mask from initialized NIC capabilities plus the reduction engine bit.
- `gaudi_collective_wait_create_jobs()` validates the wait queue as master, supports only DMA5 or TPC7 as reduction engines, creates one master job and slave jobs for enabled NICs plus the reduction queue, and stores encapsulated signal offsets when applicable.
- `gaudi_collective_wait_init_cs()` resolves the signal SOB/value, protects the signal SOB via kref, generates master wait CBs and slave wait/signal CBs, manages SOB-group reference counts and wraparound, and drops the signal fence.
- Signal and wait helper generation begins in this chunk. `gaudi_gen_signal_cb()` emits a W_S SOB increment `PACKET_MSG_SHORT`; monitor arm/fence helper construction appears after it.

## State Mutations

- `hdev->asic_prop` is extensively populated with queue properties, address ranges, MMU geometry, firmware/reset defaults, power defaults, event counts, queue/CQ/SOB/monitor bases, and device capabilities.
- `gaudi->hw_cap_initialized` is the main hardware state bitmap and gates idempotent init, teardown, event paths, MMU prep, NIC availability, and CPU-message behavior.
- `gaudi->internal_qmans[]` stores per-internal-queue PQ kernel address, DMA address, and size.
- `gaudi->collective_props` tracks SOB groups, current group index, next SOB value per stream, and master SOB masks.
- Event counters live in `gaudi->events_stat[]` and `gaudi->events_stat_aggregate[]`.
- `hdev->captured_err_info.undef_opcode` is populated by QMAN stop-on-error handling.
- Clock throttling state is updated under `hdev->clk_throttling.lock`.

## Dependencies

- Local headers provide Gaudi register maps, masks, firmware interface definitions, queue IDs, event IDs, and ASIC-specific structures: `gaudiP.h`, `mmu_general.h`, `mmu_v1_1.h`, `gaudi_masks.h`, `gaudi_fw_if.h`, `gaudi_reg_map.h`, and `gaudi_async_ids_map_extended.h`.
- Common habanalabs infrastructure supplies PCI helpers, firmware helpers, command buffer/job/userptr helpers, MMU mapping, state dump, debugfs, IRQ handling, notifier/reset handling, and queue operations.
- Kernel subsystems used include PCI/MSI, firmware loading, DMA coherent/pool allocation, gen_pool, kref, spinlock/mutex primitives, VM mapping, scatter-gather DMA, polling/time APIs, and device logging.
- Hardware register access depends on `RREG32`, `WREG32`, `WREG32_FIELD`, `RMWREG32`, `WREG32_OR`, `WREG32_AND`, and direct BAR `readq()/writeq()`.

## Risks and Edge Cases

- The driver relies on many hard-coded register offsets, queue ID ranges, and special-case topology mappings; queue enum or register-map drift can silently misroute doorbells, QMAN setup, or event attribution.
- `gaudi_get_patched_cb_extra_size()` and CB patching assume packet size tables and parsed sizes stay synchronized with packet structures. Any mismatch can under-allocate patched CB space.
- No-MMU DMA patching depends on successful host pinning and DMA mapping; zero-size DMA bypasses most validation by design.
- `gaudi_debugfs_read_dma()` temporarily alters DMA/QMAN protection and stop bits; failure paths restore local settings, but concurrent hardware activity is controlled only by the hardware queue lock and idle checks.
- Reset paths differ substantially for secure firmware, firmware-performed reset, PLDM, and driver-performed reset; partial initialization failures may leave only a subset of engines disabled before higher layers reset.
- Many functions return success when a capability is absent, especially CPU queue and MMU-dependent helpers. Callers must interpret "not initialized" as intentionally skipped behavior.
- Event handling can both notify and reset. Incorrect event classification could either mask serious hardware errors or force unnecessary hard resets.
- This chunk ends before several sync-stream helper functions finish, so behavior around fence address completion, monitor packet construction, wait CB generation, SOB reset, event enabling, and final function-pointer registration must be verified in later chunks.

## Unresolved Cross-Chunk References

- `gaudi_get_fence_addr()` starts at line 8578 and is incomplete at line 8622. The remaining queue cases, NIC handling, final address calculation, and error behavior are outside this chunk.
- `gaudi_add_mon_pkts()` and `gaudi_gen_wait_cb()` are declared and called in this chunk but implemented after line 8622.
- `gaudi_reset_sob()`, `gaudi_get_device_time()`, event enabling/ack helpers, PLL mapping, monitor validation/printing/state-dump initialization, DRAM/binning helpers, RAZWI post-check, VRM sysfs attributes, `gaudi_funcs`, and `gaudi_set_asic_funcs()` are outside this chunk.
- `gaudi_init_security()`, `gaudi_ack_protection_bits_errors()`, `gaudi_get_hw_block_id()`, `gaudi_block_mmap()`, and Coresight helpers are referenced directly or through later function-pointer registration but are not defined in this chunk.
- The final mapping from these static functions into `struct hl_asic_funcs` occurs after this chunk, so consumers of each API are inferred from names and later `rg` results rather than visible registration within the requested line range.


### chunk_b4a020d7f8e4_0002 lines 8623-9236

# Chunk Research: chunk_b4a020d7f8e4_0002

Source path: `sources/linux/drivers/accel/habanalabs/gaudi/gaudi.c`
Line range: 8623-9236

## Scope And Purpose

This chunk covers the tail of Gaudi command-buffer wait generation, several small ASIC callback implementations, the Gaudi-specific state-dump formatter hooks, sysfs attribute registration for VRM firmware version reporting, and the final `hl_asic_funcs` dispatch table installation.

The line range starts inside `gaudi_get_fence_addr()`, so the beginning of that helper is in the previous chunk. Within the visible portion, it maps TPC7 and NIC queue IDs to their `CP_FENCE2_RDATA_*` device register addresses. The rest of the chunk builds on that address resolver to generate wait command buffers, resets sync objects, exposes device time and event-enablement hooks, installs state-dump callbacks, and finally publishes the complete Gaudi ASIC function table through `gaudi_set_asic_funcs()`.

## APIs And Entry Points

The externally visible entry point in this chunk is:

- `gaudi_set_asic_funcs(struct hl_device *hdev)`: assigns `hdev->asic_funcs = &gaudi_funcs`, making the static Gaudi callback table available to the common HabanaLabs device framework.

Static callbacks and helpers defined or completed here include:

- `gaudi_get_fence_addr()`: visible tail maps `GAUDI_QUEUE_ID_TPC_7_{1,2,3}` and `GAUDI_QUEUE_ID_NIC_{0..9}_{0..3}` to CFG-space fence writeback addresses, returning `-EINVAL` for unsupported queue IDs.
- `gaudi_add_mon_pkts()`: emits three monitor programming message-short packets for monitor write-address low, write-address high, and payload data.
- `gaudi_gen_wait_cb()`: ASIC implementation for `hl_asic_funcs.gen_wait_cb`; appends monitor setup, monitor arm, and fence packets into a command buffer.
- `gaudi_reset_sob()`: ASIC implementation for `hl_asic_funcs.reset_sob`; clears one SOB register and reinitializes the tracked `kref`.
- `gaudi_get_device_time()`: reads the 64-bit PSOC timestamp counter from high and low 32-bit registers.
- `gaudi_get_hw_block_id()` and `gaudi_block_mmap()`: stub hardware-block mapping callbacks returning `-EPERM`.
- `gaudi_enable_events_from_fw()`: asks firmware/event infrastructure to enable host event interrupts by writing the Gaudi event interrupt CPU ID into either GIC `SETSPI_NSR` or a dynamic firmware-provided interrupt register.
- `gaudi_ack_mmu_page_fault_or_access_error()`: stub MMU-error acknowledgment callback returning `-EINVAL`.
- `gaudi_map_pll_idx_to_fw_idx()`: maps public Gaudi PLL IDs to firmware PLL indexes.
- `gaudi_state_dump_init()`: fills `hdev->state_dump_specs` with Gaudi sync-object names, monitor names, property array, sync-manager names, and state-dump virtual functions.
- `gaudi_get_stream_master_qid_arr()`: returns the static `gaudi_stream_master` queue-id array.
- `gaudi_set_dram_properties()`, `gaudi_set_binning_masks()`, `gaudi_send_device_activity()`: no-op success callbacks.
- `gaudi_check_if_razwi_happened()`: empty callback.
- `infineon_ver_show()`: sysfs read method for a VRM/Infineon version attribute.
- `gaudi_add_device_attr()`: adds common clock sysfs attributes and installs Gaudi VRM attributes.

The chunk also defines `gaudi_state_dump_funcs`, the Gaudi implementation of `struct hl_state_dump_specs_funcs`, with hooks for monitor validity, monitor formatting, sync-to-engine map generation, and fence formatting.

## Control Flow

`gaudi_get_fence_addr()` completes a switch over queue IDs. The visible TPC cases assign fixed TPC7 fence register offsets. NIC cases group all NIC engines by stream index; each group computes `nic_index = (queue_id - first_stream_queue_id) >> 2`, then derives an offset from `mmNIC0_QM0_CP_FENCE2_RDATA_N`, `NIC_MACRO_QMAN_OFFSET`, and `NIC_ENGINE_QMAN_OFFSET`. On success the helper returns `CFG_BASE + offset` through `addr`; on unknown IDs it returns `-EINVAL`.

`gaudi_gen_wait_cb()` is the main wait-CB flow. It casts `prop->data` to `struct hl_cb`, starts writing at `prop->size`, resolves the fence writeback address for `prop->q_idx`, logs a critical error and returns `0` if the queue ID is invalid, then emits monitor configuration packets, an arm-monitor packet, and a fence packet. The returned value is the updated command-buffer size rather than a byte count for only this helper's additions.

`gaudi_add_mon_pkts()` is straight-line packet construction. It treats `mmSYNC_MNGR_W_S_SYNC_MNGR_OBJS_MON_PAY_ADDRL_0` as the monitor base and writes short-message packets for the selected monitor's low write address, high write address, and payload. The payload is hardcoded to `1`, so the armed monitor writes `1` to the resolved fence address when the SOB condition triggers.

State dump setup has two phases. `gaudi_state_dump_init()` first inserts all static Gaudi SOB-name and monitor-name entries into the generic hash tables embedded in `hdev->state_dump_specs`, then points the generic state-dump engine at Gaudi property data and callback functions. Later, generic state-dump code can call back into `gaudi_gen_sync_to_engine_map()`, `gaudi_print_single_monitor()`, and `gaudi_print_fences_single_engine()`.

`gaudi_gen_sync_to_engine_map()` walks TPC, MME, and DMA engine sync-object configuration registers described by `sds->props`. For each nonzero/non-`0xffffffff` sync-object register value, it calls `gaudi_add_sync_to_engine_map_entry()`, which subtracts the lower CFG base bits, allocates a hash entry, records engine type/id and sync id, and inserts it into `map->tb`. Any allocation failure aborts generation and frees entries already inserted.

Monitor formatting flows through `gaudi_print_single_monitor()`. It resolves an optional monitor name, derives the monitored SOB list from the monitor ARM register mask with `gaudi_fill_sobs_from_mon()`, formats ARM mask and pending status as binary strings, combines high/low write-address fields into a 64-bit address, and appends one human-readable sentence with `hl_snprintf_resize()`.

Fence formatting in `gaudi_print_fences_single_engine()` allocates temporary arrays for queue statuses and fence counter values, reads status and fence registers from the supplied base offsets, then iterates queues. For each queue whose status has `FENCE_IN_PROGRESS`, it derives the active fence id, computes the counter and rdata CFG addresses, and appends a formatted line with engine name, stream, fence id, addresses, current fence value, and raw CP status. Cleanup paths free both temporary arrays.

The final `gaudi_funcs` initializer is declarative control flow: it binds common driver operations to Gaudi implementations, common helpers such as `hl_rreg`, `hl_wreg`, `hl_mmu_scramble_addr`, and `hl_access_dev_mem`, NULLs unsupported hooks such as `mmu_prefetch_cache_range`, `pb_print_security_errors`, and `get_dec_base_addr`, and includes the chunk-local callbacks for wait CB generation, SOB reset, device time, MMU-error ack, state dump init, stream-master IDs, RAZWI check, device activity, DRAM properties, and binning masks.

## State And Data Flow

The wait-CB path mutates the command buffer referenced by `((struct hl_cb *)prop->data)->kernel_address`. Incoming `struct hl_gen_wait_properties` fields provide the queue index, current byte offset, SOB base/mask/value, and monitor ID. `gaudi_get_fence_addr()` converts the queue index into a device CFG-space address, and packet helpers append little-endian hardware packets at successive byte offsets.

`gaudi_reset_sob()` mutates both hardware and software state: it writes zero to the selected SOB register and reinitializes the software reference counter inside `struct hl_hw_sob`. The function trusts the caller-provided `void *data` to point to a valid `struct hl_hw_sob`.

`gaudi_get_device_time()` reads two PSOC registers. It reads the upper half before the lower half and does not retry if the low register rolls over between reads, so callers receive a simple sampled 64-bit timestamp rather than an explicitly latched counter.

`gaudi_enable_events_from_fw()` reads `hdev->fw_loader.dynamic_loader.comm_desc.cpu_dyn_regs` and `hdev->asic_prop.gic_interrupts_enable` to select an interrupt-enable register. It writes the CPU interrupt ID from `gaudi_irq_map_table[GAUDI_EVENT_INTS_REGISTER]`.

State-dump initialization mutates the hash tables inside `hdev->state_dump_specs` by adding static entries from `gaudi_so_id_to_str` and `gaudi_monitor_id_to_str`; these entries are not allocated in this chunk and therefore are not freed by the generic sync-to-engine map cleanup. The generated sync-to-engine map does allocate dynamic entries with `kzalloc_obj()` and relies on `hl_state_dump_free_sync_to_engine_map()` for cleanup.

The sysfs version path reads `hdev->asic_prop.cpucp_info.infineon_version`, converts it from little endian, and prints it as a hex value into the kernel-provided sysfs buffer. `gaudi_add_device_attr()` mutates the caller-provided VRM attribute group by setting `dev_vrm_attr_grp->attrs = gaudi_vrm_dev_attrs`.

The global static `gaudi_funcs` is immutable after initialization. `gaudi_set_asic_funcs()` stores its address in `hdev`, causing later common driver flows to dispatch through this table.

## Dependencies

This chunk depends heavily on register definitions and packet formats from the Gaudi hardware headers, including `mmTPC7_QM_CP_FENCE2_RDATA_*`, `mmNIC0_QM0_CP_FENCE2_RDATA_*`, `mmSYNC_MNGR_W_S_SYNC_MNGR_OBJS_*`, `mmPSOC_TIMESTAMP_CNTCVU/L`, GIC register definitions, field masks, packet opcodes, `CFG_BASE`, `NIC_MACRO_QMAN_OFFSET`, and `NIC_ENGINE_QMAN_OFFSET`.

Command-buffer generation depends on earlier helpers outside this chunk: `gaudi_add_mon_msg_short()`, `gaudi_add_arm_monitor_pkt()`, and `gaudi_add_fence_pkt()`. The first lines of `gaudi_get_fence_addr()` are also outside this chunk and contain mappings for other DMA/TPC queue IDs.

The callback table references many Gaudi functions defined earlier in `gaudi.c` or in companion files, including initialization/finalization, queue handling, DMA, command submission, debugfs, event handling, MMU, firmware loading, context handling, collective wait, and PCI region helpers. It also references common HabanaLabs helpers from `common/`, such as DMA SG-table mapping, register access, MMU address scrambling, real page-size selection, and device-memory access.

State dump support depends on common definitions in `habanalabs.h` and implementation in `common/state_dump.c`, especially `struct hl_state_dump_specs`, `struct hl_state_dump_specs_funcs`, `struct hl_mon_state_dump`, `struct hl_sync_to_engine_map`, `hl_snprintf_resize()`, `hl_state_dump_get_monitor_name()`, `hl_state_dump_free_sync_to_engine_map()`, and `hl_sync_engine_to_string()`.

Sysfs support depends on Linux device/sysfs APIs (`dev_get_drvdata`, `DEVICE_ATTR_RO`, `struct attribute_group`) and the common helper `hl_sysfs_add_dev_clk_attr()`.

## Risks And Edge Cases

The visible start of this chunk is mid-switch. The correctness of `gaudi_gen_wait_cb()` depends on queue IDs earlier in `gaudi_get_fence_addr()` being mapped consistently with the visible TPC/NIC cases and with `gaudi_get_wait_cb_size()` from the previous chunk.

NIC fence address derivation assumes the numeric queue-ID layout permits `(queue_id - base) >> 2` to produce NIC engine index and that each stream group is spaced identically. Any enum layout change would silently generate wrong NIC fence addresses unless this formula is updated.

`gaudi_gen_wait_cb()` returns `0` on invalid queue ID even if `prop->size` was nonzero. Callers must treat zero as generation failure for this callback; otherwise a malformed or empty command buffer could be scheduled.

`gaudi_add_mon_pkts()` stores monitor message offsets in `u16`. This is safe only if the selected monitor register offsets from `monitor_base` fit in 16 bits for all valid monitor IDs.

`gaudi_reset_sob()` resets the software `kref` immediately after clearing hardware state. If external users still hold references, incorrect caller synchronization could corrupt the SOB lifetime model.

`gaudi_get_device_time()` can observe a non-atomic high/low timestamp pair if the low counter rolls over after the high read. The impact depends on how tolerant common callers are of a slightly inconsistent device-time sample.

`gaudi_print_fences_single_engine()` allocates `statuses` for `SP_ENGINE_NUM_OF_QUEUES` entries but reads statuses in a loop bounded by `SP_ENGINE_NUM_OF_FENCES`. It later indexes `statuses[i]` for queues. This is only safe when the relevant state-dump properties keep the fence count no larger than the queue count for the status array use; otherwise this is a potential out-of-bounds write/read mismatch.

The same fence formatter allocates `fences` for all fence/queue combinations but prints `fences[fence_id]`. Given the earlier fill order, this appears to fetch from the first queue's slot for that fence rather than `fences[i + fence_id * queue_count]`, unless the hardware layout or property naming intentionally makes `fence_id` sufficient. This should be checked against surrounding state-dump expectations.

The stub callbacks returning success (`gaudi_set_dram_properties()`, `gaudi_set_binning_masks()`, `gaudi_send_device_activity()`) can make common code believe a feature is supported even though Gaudi has no action here. Conversely, stubs returning `-EPERM` or `-EINVAL` intentionally disable block mmap and MMU-error ack functionality for this ASIC.

`sprintf()` in `infineon_ver_show()` follows common sysfs style for small outputs, but it relies on the kernel sysfs buffer being large enough. The value source is little-endian firmware-provided state, so stale or uninitialized `cpucp_info` would be surfaced directly to userspace.

## Unresolved Cross-Chunk References

The beginning of `gaudi_get_fence_addr()` and the packet helpers used by wait generation are in the previous chunk. Those lines define the mappings for DMA and earlier TPC queues, packet sizes, opcodes, and field preparation details needed to validate the full wait-CB format.

Most functions installed into `gaudi_funcs` are defined earlier in this file or in companion Gaudi modules. Whole-file research must connect this final dispatch table back to the initialization, queue, firmware, MMU, debug, and reset implementations it names.

The static arrays consumed by state dump initialization, including `gaudi_so_id_to_str`, `gaudi_monitor_id_to_str`, `gaudi_state_dump_specs_props`, `gaudi_sync_manager_names`, and `gaudi_stream_master`, are defined outside this chunk. Their exact contents determine the completeness and correctness of state-dump output and stream-master queue mapping.

The generic callers of `gen_wait_cb`, `reset_sob`, `state_dump_init`, `get_device_time`, `enable_events_from_fw`, and the other callback-table slots live in common HabanaLabs code. Those callers define required locking, lifetime, error handling, and buffer-size assumptions not visible in this chunk.

`gaudi_ack_protection_bits_errors()` is assigned in this callback table but implemented in `gaudi_security.c`, not in this source chunk. Coresight hooks are similarly implemented in `gaudi_coresight.c`.

The file ends at line 9236, so there is no later code in `gaudi.c` for this chunk to resolve. Integration continues through common device probe logic that calls `gaudi_set_asic_funcs()` based on device type.

