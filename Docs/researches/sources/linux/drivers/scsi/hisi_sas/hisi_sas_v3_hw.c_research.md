# Research: sources/linux/drivers/scsi/hisi_sas/hisi_sas_v3_hw.c

## Purpose

This file implements the PCI-backed HiSilicon SAS v3 hardware driver. It provides the v3 register programming, PHY control, command preparation, completion handling, interrupt handling, reset, power-management, debugfs, and PCI driver glue needed to expose the controller through the shared HiSilicon SAS/libsas/SCSI stack.

The file is hardware-facing: most of its constants are register offsets, bit masks, queue geometry, interrupt indices, debugfs register layouts, and protocol-specific command-header fields. Its central role is to translate libsas `sas_task` work and SCSI host configuration into v3 command descriptors, DMA tables, MSI interrupts, completion queues, and controller reset sequences.

## Important APIs and Data Structures

- Module parameters:
  - `intr_conv` controls completion interrupt convergence.
  - `prot_mask` overrides supported DIF/DIX protection capabilities within `HISI_SAS_PROT_MASK`.
  - `experimental_iopoll_q_cnt` reserves high-index queues for blk-mq polling.
- Register helpers:
  - `hisi_sas_read32()` and `hisi_sas_write32()` access global registers.
  - `hisi_sas_phy_read32()` and `hisi_sas_phy_write32()` access per-PHY registers using a `0x400 * phy_no` stride.
  - `hisi_sas_read32_poll_timeout*` wrap Linux polling helpers for controller state waits.
- Hardware callback table:
  - `hisi_sas_v3_hw` is the v3 implementation of `struct hisi_sas_hw`.
  - It supplies callbacks for ITCT setup/clear, wide-port bitmap lookup, SSP/SMP/STP/abort command preparation, delivery start, PHY init/start/disable/reset/linkrate, device deregistration, soft reset, physical state, GPIO writes, command-drain waiting, event collection, and debugfs snapshots.
- SCSI host template:
  - `sht_v3_hw` binds the driver into SCSI/libsas with queue mapping, scan hooks, device configuration, host reset, host tag set use, protection SG sizing, sysfs attributes, and `mq_poll`.
- PCI driver:
  - `sas_v3_pci_driver` registers probe/remove, PCI IDs, PCI error handlers, and PM ops.
  - The supported table contains Huawei PCI device `0xa230` mapped to `hip08`.
- Queue and command structures visible through this file:
  - `struct hisi_hba` is the per-controller state accessed through `shost_priv()`.
  - `struct hisi_sas_dq`, `struct hisi_sas_cq`, `struct hisi_sas_slot`, `struct hisi_sas_cmd_hdr`, `struct hisi_sas_complete_v3_hdr`, `struct hisi_sas_itct`, `struct hisi_sas_iost`, and debugfs snapshot buffers carry queue, slot, table, and diagnostic state.
  - `struct sas_task`, `struct domain_device`, `struct hisi_sas_device`, and `struct task_status_struct` are the protocol-facing objects consumed or updated by command preparation and completion paths.

## Control Flow

Probe starts in `hisi_sas_v3_probe()`. It enables the PCI device, maps BAR 5, sets a 64-bit coherent DMA mask, allocates a `Scsi_Host` plus `struct hisi_hba` via `hisi_sas_shost_alloc_pci()`, initializes SAS HA pointers, adjusts SCSI limits, optionally configures protection capabilities, preallocates MSI vectors in `interrupt_preinit_v3_hw()`, calls `scsi_add_host()`, registers the SAS HA, initializes hardware and interrupts with `hisi_sas_v3_init()`, scans the host, creates debugfs when enabled, and configures runtime PM.

Hardware initialization flows through `hisi_sas_v3_init()` to `hw_init_v3_hw()`. `hw_init_v3_hw()` performs `reset_hw_v3_hw()`, waits for reset, calls `init_reg_v3_hw()`, invokes an ACPI DSM for MSI error handling, and checks ACPI power manageability. `init_reg_v3_hw()` enables delivery queues, programs global timing/coalescing/error/AXI/LED registers, enables interrupts, configures per-PHY link rates and timers, records default FFE settings for BIST, programs DQ/CQ DMA base addresses and depths, and writes ITCT/IOST/breakpoint/initial-FIS DMA addresses.

PHY setup and link events are split between control callbacks and IRQ handlers. `start_phy_v3_hw()` writes the identify frame, enables DC optimization, and enables the PHY. `phy_up_v3_hw()` decodes link rate, port ID, SAS/SATA context, identify/FIS data, updates `asd_sas_phy` and `hisi_sas_phy`, marks the PHY attached, and notifies the shared layer with `HISI_PHYE_PHY_UP_PM`. `phy_down_v3_hw()` records down counts, notifies link loss, clears control bits, and acknowledges interrupts. Broadcast change events call `hisi_sas_phy_bcast()`.

Command submission uses callback-specific preparation:

- `prep_ssp_v3_hw()` builds SSP command or TMF headers, maps data and DIF SGEs, copies the LUN/CDB/TMF payload, optionally emits protection IU fields, and sets transfer length.
- `prep_smp_v3_hw()` maps the SMP request SG directly as the command table and prepares a high-priority SMP descriptor.
- `prep_ata_v3_hw()` builds SATA/STP descriptors, handles direct-attached versus expander-attached routing, NCQ tag injection, SRST, unconstrained commands, PRD setup, and H2D FIS copy.
- `prep_abort_v3_hw()` emits internal abort descriptors using device ID, abort type, SATA flag, port, and target tag.
- `start_delivery_v3_hw()` walks ready slots on a delivery queue, removes them from the pending list, uses `smp_rmb()` to observe slot construction, and writes the DQ write pointer.

Completion runs through `cq_interrupt_v3_hw()` and `cq_thread_v3_hw()` for interrupt queues or `queue_complete_v3_hw()` for poll queues. `complete_v3_hw()` reads the CQ write pointer, processes each completion header, routes valid IPTT values to `slot_complete_v3_hw()`, handles SATA disk error completions specially with link aborts, advances the CQ read pointer, and returns the completed count. `slot_complete_v3_hw()` decodes abort statuses, completion errors, protocol-specific responses, SATA FIS completion, SMP response copyout, task state bits, slot freeing, HA frozen state, and final `task_done()` invocation.

Error and reset flow is interrupt-driven and workqueue-assisted. Channel interrupt handlers decode per-PHY `CHL_INT0/1/2`; port AXI and multi-bit ECC errors log details and queue `hisi_hba->rst_work`. `fatal_axi_int_v3_hw()` masks fatal sources, decodes fatal AXI/FIFO/poison/LM/abort errors, optionally requests AXI master shutdown on older revisions, delegates ECC handling, completes ITCT-clear waiters, acknowledges sources, and restores masks. `soft_reset_v3_hw()` disables interrupts, disables the host, reinitializes memory, and redoes hardware init.

Remove and lifecycle cleanup are in `hisi_sas_v3_remove()`: runtime PM is resumed, debugfs is removed, SAS HA is unregistered, reset work is flushed, the SAS host is removed, IRQs are freed, HiSilicon SAS allocations are freed, and the SCSI host reference is dropped.

Suspend/resume use `_suspend_v3_hw()` and `_resume_v3_hw()`. Suspend blocks requests, rejects new commands, flushes work, disables interrupts and the host, resets memory, releases tasks, and suspends the SAS HA. Resume unblocks requests, clears reject state, prepares the HA, reinitializes hardware, restarts PHYs, resumes HA asynchronously, and clears reset state.

Debugfs support creates diagnostic trees for BIST, register dumps, PHY down counters, and trace FIFO configuration. Snapshot capture blocks SCSI requests, waits for completions, rejects new commands, syncs CQs, disables delivery queues, copies global/port/AXI/RAS/CQ/DQ/ITCT/IOST state, restores delivery queues, and unblocks requests.

## Dependencies

This file depends on Linux PCI, ACPI, DMA, IRQ/MSI, blk-mq, PM runtime, debugfs, seq_file, libata, libsas, and SCSI mid-layer services. It includes `hisi_sas.h`, which supplies shared HiSilicon SAS state, constants, and helpers such as `hisi_sas_alloc()`, `hisi_sas_free()`, `hisi_sas_get_fw_info()`, `hisi_sas_init_mem()`, `hisi_sas_stop_phys()`, `hisi_sas_phy_enable()`, `hisi_sas_notify_phy_event()`, `hisi_sas_sata_done()`, `hisi_sas_slot_task_free()`, `hisi_sas_rst_work_handler()`, and SAS HA registration-related glue.

The SCSI mid-layer dependency is explicit through `scsi_host_alloc()`, `scsi_add_host()`, `scsi_scan_host()`, `scsi_remove_host()`, `scsi_host_put()`, request blocking/unblocking, protection capability setup, host template callbacks, and blk-mq polling/queue mapping. PCI and ACPI dependencies are central because reset uses ACPI `_RST` and DSM methods, interrupts use MSI vectors from the PCI core, and BAR 5 is the register aperture.

## Integration Points

- SCSI integration: `sht_v3_hw` defines the host template consumed by `scsi_host_alloc()` and later registered by `scsi_add_host()`. The file sets host queue depth, CDB length, LUN range, ID range, queue maps, protection, and sysfs attributes.
- libsas integration: the probe path populates `struct sas_ha_struct`, registers it through `sas_register_ha()`, and routes PHY/device/task events through libsas helpers and callbacks in `hisi_sas_v3_hw`.
- blk-mq integration: MSI vector counts determine `shost->nr_hw_queues`; `hisi_sas_map_queues()` maps default queues by IRQ affinity and poll queues through `blk_mq_map_queues()`. `queue_complete_v3_hw()` backs `.mq_poll`.
- PCI integration: `sas_v3_pci_driver` owns the device ID table, PM ops, FLR/error callbacks, probe, and remove. `hisi_sas_v3_destroy_irqs()` complements the devm IRQ requests in remove.
- Runtime PM integration: probe configures autosuspend and child-ignore behavior; PHY-up increments PM usage for deferred work; SCSI device configuration adds runtime-PM device links to keep the host active while child devices are active.
- debugfs/sysfs integration: host sysfs attributes expose interrupt convergence, interrupt coalescing, and poll queue counts; debugfs exposes BIST controls, register dumps, trace FIFO controls, and PHY down counts.

## Risks

- Hardware register programming is revision-sensitive. Several branches depend on `pdev->revision`, ACPI methods, and firmware-provided PHY/queue counts, so incorrect firmware data or unexpected revisions can lead to bad register programming.
- Interrupt and reset paths are concurrency-heavy. They interact with hard IRQ, threaded IRQ, workqueues, task state locks, CQ polling locks, PM runtime, and SCSI request blocking. Missed ordering around `HISI_SAS_REJECT_CMD_BIT`, queue pointers, or reset flags could race with submission or completion.
- Completion handling trusts valid IPTT-to-slot mappings when within range. Stale slot state, late completions during abort/reset, or SATA NCQ error handling can cause link aborts and task callbacks to interleave with teardown.
- Debugfs BIST and FIFO controls directly manipulate PHY registers. Invalid or poorly timed debugfs writes can disrupt live PHY operation, though many writes are guarded when BIST is enabled and some values are validated.
- `clear_itct_v3_hw()` relies on a completion signaled by fatal interrupt handling. Masking, lost interrupts, or invalid device IDs cause timeout and leave cleanup recovery to callers.
- Suspend/resume error recovery has multiple partial-restoration paths. Failures after requests are blocked or interrupts disabled must restore flags, interrupts, host enablement, and SCSI request flow in the right order.
- ACPI reset is mandatory in `reset_hw_v3_hw()`; systems without `_RST` fail hardware init.

## Test/Build Signals

- Build coverage should include this PCI driver with the HiSilicon SAS shared code and libsas/SCSI/PCI/ACPI dependencies enabled. Important compile-time signals are the `struct hisi_sas_hw` and `struct scsi_host_template` initializer fields matching their declarations, and all register/debugfs constants resolving from `hisi_sas.h`.
- Probe-time runtime signals include successful PCI BAR 5 mapping, 64-bit DMA mask setup, firmware PHY/queue validation, MSI vector allocation, `scsi_add_host()`, `sas_register_ha()`, `hisi_sas_v3_init()`, and `scsi_scan_host()`.
- Operational signals include link-up/down log messages, populated SAS/SATA identify data, CQ completions advancing read pointers, task status propagation for SSP/SMP/SATA, and no stuck commands in `wait_cmds_complete_timeout_v3_hw()`.
- Error-path signals include queued reset work on fatal AXI/ECC/channel errors, ITCT clear completion or timeout logging, successful `soft_reset_v3_hw()`, and FLR prepare/done logs.
- PM signals include suspend blocking requests and disabling the host without timeout, resume reinitializing hardware and PHYs, and runtime PM device links being created for non-enclosure SCSI devices.
- Debugfs signals include successful creation/removal of BIST, dump, FIFO, and PHY down count entries; triggering a dump should increment `latest_dump` and make per-dump files readable instead of returning `-EPERM`.
