# Research: sources/linux/drivers/net/ethernet/sfc/siena/farch.c

## Purpose

`farch.c` implements Falcon-architecture support for the Solarflare/SFC Siena network driver. It is the hardware-facing implementation for SFC9000-family DMA queues, event queues, interrupt handling, RSS indirection, resource sizing, common NIC initialisation, and Siena/Falcon filter-table management. The file bridges higher-level driver objects such as `struct efx_nic`, `struct efx_channel`, `struct efx_tx_queue`, `struct efx_rx_queue`, and generic `struct efx_filter_spec` onto Falcon/Siena MMIO registers, SRAM buffer-table entries, event formats, and hardware filter tables.

## Important APIs and Data Structures

- Queue lifecycle APIs: `efx_farch_tx_probe()`, `efx_farch_tx_init()`, `efx_farch_tx_write()`, `efx_farch_tx_fini()`, `efx_farch_tx_remove()`, `efx_farch_rx_probe()`, `efx_farch_rx_init()`, `efx_farch_rx_write()`, `efx_farch_rx_fini()`, `efx_farch_rx_remove()`, `efx_farch_ev_probe()`, `efx_farch_ev_init()`, `efx_farch_ev_process()`, `efx_farch_ev_fini()`, and `efx_farch_ev_remove()`.
- DMA flush/reset APIs: `efx_farch_fini_dmaq()` flushes active TX/RX queues before descriptor rings are unpinned; `efx_farch_finish_flr()` resets stale flush accounting after function-level reset.
- Interrupt APIs: `efx_farch_irq_enable_master()`, `efx_farch_irq_disable_master()`, `efx_farch_irq_test_generate()`, `efx_farch_legacy_interrupt()`, `efx_farch_msi_interrupt()`, and `efx_farch_fatal_interrupt()`.
- Resource/RSS/common-init APIs: `efx_farch_dimension_resources()`, `efx_farch_init_common()`, `efx_farch_rx_push_indir_table()`, `efx_farch_rx_pull_indir_table()`, and `efx_farch_fpga_ver()`.
- Filter APIs: `efx_farch_filter_insert()`, `efx_farch_filter_remove_safe()`, `efx_farch_filter_get_safe()`, `efx_farch_filter_clear_rx()`, `efx_farch_filter_count_rx_used()`, `efx_farch_filter_get_rx_ids()`, `efx_farch_filter_table_probe()`, `efx_farch_filter_table_restore()`, `efx_farch_filter_table_remove()`, `efx_farch_filter_update_rx_scatter()`, `efx_farch_filter_sync_rx_mode()`, and optional `efx_farch_filter_rfs_expire_one()`.
- Internal filter structures:
  - `enum efx_farch_filter_type` distinguishes TCP/UDP full/wildcard, MAC full/wildcard, and default unicast/multicast filters.
  - `enum efx_farch_filter_table_id` maps filter classes to RX IP, RX MAC, RX default, and TX MAC tables.
  - `struct efx_farch_filter_spec` is the compact hardware-oriented filter representation.
  - `struct efx_farch_filter_table` tracks table address, size, step, used bitmap, saved specs, and per-type search limits.
  - `struct efx_farch_filter_state` owns the table array and an `rw_semaphore` guarding filter state.
- Special buffer helpers manage descriptor/event rings in the hardware buffer table: `efx_alloc_special_buffer()`, `efx_init_special_buffer()`, `efx_fini_special_buffer()`, and `efx_free_special_buffer()`.

## Control Flow

Register self-test uses `efx_farch_test_registers()` to read each tested register, sweep writable bits under a mask, write isolated set/clear patterns, compare masked readback, and finally restore the original value. A mismatch returns `-EIO` and logs the written/read values.

TX setup allocates a special buffer for the hardware descriptor ring, writes buffer-table entries, programs the TX descriptor pointer table and pacing table, then uses `efx_farch_tx_write()` on the fast path. `efx_farch_tx_write()` copies queued software TX buffers into hardware descriptors, issues `wmb()` before hardware notification, and either pushes the first descriptor with `efx_farch_push_tx_desc()` or rings the write-pointer doorbell with `efx_farch_notify_tx_desc()`. TX completion events are consumed by `efx_farch_handle_tx_event()` and passed to `efx_siena_xmit_done()`.

RX setup mirrors TX: allocate and pin a descriptor ring, program the RX descriptor pointer table, and notify descriptor availability through `efx_farch_rx_write()`. RX event processing validates descriptor ordering, handles scatter/continuation fragments, derives checksum/discard flags, checks multicast hash match state, and dispatches completed packets to `efx_siena_rx_packet()`. Bad indexes can be treated as a partial scatter truncation, otherwise they schedule a disabling reset.

Queue shutdown calls `efx_farch_do_flush()` unless the NIC is in recovery or DMA is already disabled. It starts TX flushes, queues RX flushes, limits concurrent RX flush requests to `EFX_RX_FLUSH_COUNT`, optionally offloads RX flushing to SR-IOV firmware, and waits for driver-generated drain events to decrement `active_queues`. Timeouts force accounting back to zero and report `-ETIMEDOUT`.

Event processing loops from `channel->eventq_read_ptr` until an all-ones empty event is reached or RX budget is consumed. Each event is cleared to all ones, decoded by `FSF_AZ_EV_CODE`, and dispatched to RX, TX, generated-event, driver-event, optional SR-IOV user-event, MCDI-event, or global-event handling. Generated events implement internal channel messages for event tests, deferred RX refills, and flush drains.

Interrupt handling is intentionally shallow. Legacy interrupts read and acknowledge `FR_BZ_INT_ISR0`, handle fatal interrupt bits through the DMA-disabling fatal path, schedule channel processing for signalled event queues, and includes fallback handling for a zero ISR read. MSI/MSI-X handling trusts the interrupt context, checks fatal status on the fatal vector, and schedules the channel.

Filter insertion converts a generic `struct efx_filter_spec` to an internal spec, chooses the hardware table, searches by Falcon LFSR hash plus odd increment, enforces priority/replace rules, updates search limits, writes the table entry, and returns an encoded filter ID. Removal validates decoded ID/table/index/priority, clears the entry or restores an overridden automatic default filter, and may lower search limits only when a table becomes empty. Restore replays saved software specs to hardware after reset.

## Dependencies

- Local driver headers: `net_driver.h`, `bitfield.h`, `efx.h`, `rx_common.h`, `tx_common.h`, `nic.h`, `farch_regs.h`, `sriov.h`, `siena_sriov.h`, `io.h`, and `workarounds.h`.
- Linux kernel APIs: PCI (`pci_clear_master()`), interrupts, atomics, wait queues, spin/rw locks, DMA addresses, `bitmap_*`, `vzalloc()`, `ether_crc_le()`, netdevice address locks, and feature flags such as `NETIF_F_RXALL`.
- Hardware bitfield macros from `bitfield.h` populate and extract `efx_oword_t`, `efx_qword_t`, and `efx_dword_t` register formats using field constants from `farch_regs.h`.
- SR-IOV paths are conditional on `CONFIG_SFC_SIENA_SRIOV`; RFS expiration is conditional on `CONFIG_RFS_ACCEL`.

## Integration Points

- Higher-level channel allocation and NIC type hooks call these functions through the Siena/Falcon NIC operation tables.
- TX/RX common code supplies software queue objects and receives completions through `efx_siena_xmit_done()`, `efx_siena_rx_packet()`, and `efx_siena_fast_push_rx_descriptors()`.
- Reset/recovery code is invoked through `efx_siena_schedule_reset()`, `efx_siena_try_recovery()`, and `RESET_TYPE_*` paths.
- MCDI and SR-IOV event integration happens through `efx_siena_mcdi_process_event()`, `efx_siena_mcdi_flush_rxqs()`, and `efx_siena_sriov_*()` hooks.
- Network receive-mode programming updates `efx->unicast_filter` and `efx->multicast_hash`, while hardware filters are managed through the generic filter-spec contract in `filter.h`.

## Risks

- MMIO ordering is critical. Descriptor writes rely on `wmb()` before doorbells, and missing barriers could let hardware fetch stale descriptors.
- Filter hashing/search limits are hardware-sensitive. Incorrect search-depth updates can make valid filters unreachable or turn a full table into long insertion stalls; the code uses hard limits because hardware can time out beyond roughly 200 probes.
- Flush completion depends on event delivery. If bus mastering is disabled, EEH recovery is active, or events are lost, queue accounting can remain stale; `efx_farch_finish_flr()` exists specifically to clear this after FLR.
- RX scatter and bad-index handling has reset-level blast radius. Misclassifying a recoverable scatter truncation as descriptor loss, or vice versa, affects data loss and reset behavior.
- Default filters are represented as control-register state rather than regular table entries, so clear/restore/remove paths must avoid treating them like normal MMIO table rows.
- SR-IOV and RFS paths are compile-time optional and can hide integration regressions unless both configurations are built.

## Test and Build Signals

- Build coverage should include this file with and without `CONFIG_SFC_SIENA_SRIOV` and `CONFIG_RFS_ACCEL`, because both add branches and external hooks.
- Register access correctness is partly covered by `efx_farch_test_registers()` and interrupt/event self-test generation through `efx_farch_ev_test_generate()` and `efx_farch_irq_test_generate()`.
- Runtime signals include successful queue probe/init/fini cycles, no DMA flush timeout from `efx_farch_fini_dmaq()`, correct TX/RX completion flow under load, stable reset recovery after FLR/EEH, and filter insert/remove/get/list behavior for manual, auto, required, and hint priorities.
- Hardware or emulator testing is important; the core behavior depends on Falcon/Siena MMIO side effects, event queue formats, and descriptor-cache SRAM layout that unit tests cannot fully model.
