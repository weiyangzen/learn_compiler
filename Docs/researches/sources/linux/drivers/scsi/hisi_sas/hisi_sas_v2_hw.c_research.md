# Research: sources/linux/drivers/scsi/hisi_sas/hisi_sas_v2_hw.c

## Purpose

`hisi_sas_v2_hw.c` is the hardware-version implementation for HiSilicon SAS v2 controllers. It provides the shared HISI SAS core with v2-specific register programming, reset and soft-reset behavior, interrupt mapping, queue completion handling, PHY/link management, SATA/STP support, abort preparation, SGPIO writes, and platform-driver matching for `"hisilicon,hip06-sas-v2"`, `"hisilicon,hip07-sas-v2"`, and ACPI `"HISI0162"`.

Compared with the v1 driver, v2 expands protocol support to SATA/STP, supports 12 Gbps links, uses threaded completion interrupts, has queue-affinity setup, includes controller-reset recovery paths for several fatal conditions, and carries multiple SoC workaround paths.

## Important APIs and Data Structures

- `struct hisi_sas_complete_v2_hdr` is the four-dword v2 completion queue entry. `dw0` contains status, response/error flags, error phase, and abort status; `dw1` carries IPTT/device fields; `act` is used for NCQ completion bitmaps; `dw3` is additional completion data.
- `struct hisi_sas_err_record_v2` stores transport TX/RX failure masks, DMA TX error, SIPC RX error, and DMA RX error fields used by `slot_err_v2_hw()`.
- `struct hisi_sas_hw_error` arrays describe ECC, AXI, FIFO, and per-port errors. `one_bit_ecc_errors`, `multi_bit_ecc_errors`, `port_ecc_axi_error`, `fatal_axi_errors`, `axi_error`, and `fifo_error` allow common bit-mask based error logging and reset scheduling.
- `slot_index_alloc_quirk_v2_hw()` implements an IPTT allocation workaround: non-SATA commands use odd indexes starting at 1, while SATA devices receive even indexes within per-device 64-slot windows.
- `alloc_dev_quirk_v2_hw()` allocates `hisi_sas_device` entries, giving SATA devices even device ids and a separate `sata_idx` from `sata_dev_bitmap`.
- `setup_itct_v2_hw()` creates ITCT entries for SAS, expander, SATA, and STP devices. It distinguishes direct SATA from expander-parented STP and sets v2 timing fields.
- `clear_itct_v2_hw()` clears an ITCT entry through the `ITCT_CLR` register twice and waits for completion signaled by the fatal AXI/ITCT interrupt path.
- `prep_smp_v2_hw()`, `prep_ssp_v2_hw()`, `prep_ata_v2_hw()`, and `prep_abort_v2_hw()` build v2 hardware command headers for SMP, SSP, SATA/STP, and internal abort tasks.
- `slot_complete_v2_hw()` is the central completion translator. It handles abort completion statuses, error-record completions, SSP/SMP/SATA success, aborted-task races, host freeze checks, slot freeing, and task callbacks.
- `hisi_sas_v2_hw` is the shared-core callback table, including v2-only callbacks such as `interrupt_preinit`, `slot_index_alloc`, `alloc_dev`, `free_device`, `prep_stp`, `prep_abort`, `get_events`, `soft_reset`, `get_phys_state`, `write_gpio`, `wait_cmds_complete_timeout`, and queue mapping through `sht_v2_hw`.

## Control Flow

Probe enters through `hisi_sas_v2_probe()`, which delegates to `hisi_sas_probe(pdev, &hisi_sas_v2_hw)`. Before normal interrupt registration, `hisi_sas_v2_interrupt_preinit()` obtains up to 128 platform IRQs with affinity information and sets `shost->nr_hw_queues` / `hisi_hba->cq_nvecs` from the number of completion vectors.

Initialization uses `hisi_sas_v2_init()`. It clears the SATA-device bitmap, runs `hw_init_v2_hw()` to reset and initialize registers, then calls `interrupt_init_v2_hw()` to register PHY, SATA, fatal, and threaded CQ handlers from the IRQ map.

Reset disables delivery queues, disables PHYs, waits for DMA TX/RX idle per PHY, waits for AXI idle, and then performs ACPI `_RST` or syscon/regmap reset and clock cycling. The reset mask is wider for 9-PHY hardware.

`init_reg_v2_hw()` writes global queue, AXI, retry, timeout, coalescing, interrupt mask, hyper-stream, and ECC-mask registers. It handles the `hip06-sas-v2-quirk-amt` property, optionally maps `hisilicon,signal-attenuation` values to a PHY-control tuning constant, configures each PHY, writes delivery/completion queue DMA bases, and installs ITCT, IOST, breakpoint, SATA breakpoint, and initial-FIS DMA addresses.

PHY startup is direct: `phys_init_v2_hw()` enables only libsas-enabled PHYs. `start_phy_v2_hw()` writes the identify frame, configures PHY optimization, and enables the PHY. `phy_hard_reset_v2_hw()` disables/re-enables the PHY and may set a TX hard-reset bit for SAS end devices.

PHY up/down interrupts are grouped. `int_phy_updown_v2_hw()` reads a hardware bitmap of affected PHYs, inspects each `CHL_INT0` state, and dispatches to `phy_up_v2_hw()` or `phy_down_v2_hw()`. SAS phy-up reads identify frame, port id, link rate, and notifies libsas; SATA link-up is handled separately by `sata_int_v2_hw()` when an initial D2H FIS arrives.

Channel interrupts are handled by `int_chnl_int_v2_hw()`. It masks the grouped interrupt while processing, logs per-port ECC/AXI issues and queues reset work, handles identify timeout with link-reset notification, handles broadcast change and OOB-ready events, acknowledges channel status, and restores the previous mask.

Command submission follows the shared-core slot path. Preparation callbacks fill hardware headers and buffers. `start_delivery_v2_hw()` advances the delivery queue write pointer to the last contiguous ready slot after an SMP read barrier.

Completion handling is split between a top half and threaded handler. `cq_interrupt_v2_hw()` acknowledges the output-queue interrupt and wakes the thread. `cq_thread_v2_hw()` optionally tries to re-enable temporarily rejected STP links, reads the CQ write pointer, handles NCQ completions through the `act` bitmap and ITCT NCQ tag storage, handles non-NCQ completions by IPTT, calls `slot_complete_v2_hw()`, and updates the CQ read pointer.

Soft reset uses `soft_reset_v2_hw()`: interrupts are disabled and synchronized, delivery queues stopped, PHYs stopped, AXI bus closed and waited idle, shared memory reinitialized, normal hardware init rerun, and STP links initially rejected as part of a workaround. Timer callbacks later toggle `CON_CONTROL` to manage the STP link workaround.

## Dependencies

This file depends on the shared HISI SAS core through `hisi_sas.h`, including core structures, slot memory helpers, SATA completion helper `hisi_sas_sata_done()`, reset work, PHY event notification, queue arrays, device arrays, and platform probe/remove wrappers.

It depends on libsas, libata, and SCSI block-multiqueue integration through `sas_task`, `domain_device`, `sas_ata_task`, `ata_queued_cmd`, `sas_ata_device_link_abort()`, `sas_ssp_task_response()`, `sas_task_abort()`, `sas_ha_struct`, `sas_ata_sdev_attr_group`, `Scsi_Host`, and `blk_mq_queue_map`.

It uses kernel IRQ affinity APIs, threaded IRQs, timers, workqueues, platform IRQ maps, ACPI reset, syscon/regmap reset, MMIO, endian helpers, DMA scatterlists, completions, cpumasks, SGPIO register access, and device properties.

## Integration Points

- Platform binding is provided by OF compatibles `"hisilicon,hip06-sas-v2"` and `"hisilicon,hip07-sas-v2"`, plus ACPI id `"HISI0162"`.
- `sht_v2_hw` integrates with SCSI/libsas and enables host tagset queueing, `map_queues_v2_hw()`, host sysfs attributes, and ATA sdev attribute groups.
- `hisi_sas_v2_interrupt_preinit()` and `map_queues_v2_hw()` integrate hardware CQ vectors with block multiqueue CPU mapping by reading IRQ affinity masks from `irq_map[96 + queue]`.
- The callback table advertises v2 command preparation for SSP, SMP, STP/SATA, and internal aborts, making it a fuller protocol implementation than v1.
- SATA link integration uses per-PHY initial-FIS memory, synthesizes a SAS address for the attached SATA device, fills `sas_phy->frame_rcvd`, marks `SATA_OOB_MODE`, and notifies `HISI_PHYE_PHY_UP`.
- Device allocation/free integrate with SATA workarounds through `sata_dev_bitmap`, even device ids, and per-SATA IPTT windows.
- ITCT clear completion is integrated through the fatal AXI interrupt handler, which detects `ENT_INT_SRC3_ITC_INT_OFF`, clears `ITCT_CLR`, and completes `sas_dev->completion`.

## Risks

- Several paths encode SoC workarounds: odd/even IPTT allocation, SATA even device ids, STP link rejection/acceptance timers, internal abort break timer, AM max-transmission property handling, and 66 MHz PHY control programming. These are easy to regress because they are hardware-behavior contracts rather than generic SAS logic.
- Completion handling for NCQ relies on `complete_hdr->act` and packed NCQ tags in ITCT `qw4_15`; corrupted device ids or tag fields could index the wrong slot.
- `clear_itct_v2_hw()` waits on a completion pointer stored in `sas_dev`; missing or delayed ITCT interrupts cause timeout and leave device teardown uncertain.
- Fatal ECC and AXI handlers generally queue controller reset work rather than panicking. This improves recovery but introduces concurrency risk with in-flight tasks, frozen hosts, and IRQ synchronization.
- `disable_phy_v2_hw()` closes the AXI bus and may queue reset work if a SATA PHY cannot be safely disabled. Incorrect idle detection could either reset unnecessarily or disable with pending traffic.
- `interrupt_disable_v2_hw()` synchronizes 128 platform IRQs, assuming the platform IRQ resource layout matches the v2 interrupt map.
- `sata_int_v2_hw()` creates synthetic attached SAS addresses from host number and PHY number; uniqueness depends on those values being stable within the system context.
- Error-to-status translation in `slot_err_v2_hw()` is complex and protocol-specific. Misclassified errors can cause inappropriate retry, abort, phy-down, or protocol-response behavior.

## Test and Build Signals

- Build coverage must include the shared HISI SAS core plus kernel SCSI, libsas, libata, IRQ affinity, platform, ACPI/regmap, and block multiqueue support. This source is not standalone-compilable.
- Firmware-node validation should exercise `check_fw_info_v2_hw()`, which permits 0 through 9 PHYs and 0 through 16 queues.
- Probe/init validation should observe successful IRQ-affinity preinit, hardware reset, register initialization, and registration of grouped PHY, SATA, fatal, and threaded CQ IRQs.
- PHY tests should cover SAS identify-frame link-up, SATA initial-FIS link-up, PHY down, broadcast change, OOB-ready, hard reset, and event counter collection through `phy_get_events_v2_hw()`.
- IO tests should cover SSP, SMP, SATA non-NCQ, SATA NCQ completion via `act`, task-management functions, internal abort completion statuses, and abort timeout break behavior.
- Recovery tests should trigger or simulate multi-bit ECC, AXI/FIFO, per-port DMA ECC/AXI, failed safe PHY disable, and soft reset paths, checking that reset work and interrupt masking/unmasking behave as expected.
- Queue-affinity tests should inspect `shost->nr_hw_queues`, CQ interrupt masks, and `map_queues_v2_hw()` CPU-to-hardware-queue mapping from IRQ affinity.
- SGPIO tests should cover supported `SAS_GPIO_REG_TX` writes and unsupported register types returning `-EINVAL`; absence of `sgpio_regs` returns `-EOPNOTSUPP`.
