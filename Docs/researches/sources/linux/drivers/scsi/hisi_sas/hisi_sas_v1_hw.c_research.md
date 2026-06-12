# Research: sources/linux/drivers/scsi/hisi_sas/hisi_sas_v1_hw.c

## Purpose

`hisi_sas_v1_hw.c` is the hardware-version implementation for the HiSilicon SAS v1 controller. It binds the shared HISI SAS core to v1 register layouts, queue formats, PHY startup behavior, interrupt topology, reset method, and platform-driver matching for `"hisilicon,hip05-sas-v1"` / ACPI `"HISI0161"`.

The file implements a `struct hisi_sas_hw` callback table consumed by `hisi_sas_probe()`. Its functional scope is SAS SSP and SMP initiator traffic. SATA/STP paths are not implemented here; completion and error paths log SATA/STP as unsupported.

## Important APIs and Data Structures

- `struct hisi_sas_complete_v1_hdr` is the v1 completion queue entry. It contains one little-endian `data` word with IPTT, completion, response, error-record, and invalid-DQE bits.
- `struct hisi_sas_err_record_v1` mirrors the v1 status-buffer error record: DMA TX/RX error bits, transport TX failure bits, and transport RX failure bits.
- `setup_itct_v1_hw()` fills `struct hisi_sas_itct` entries for SAS end devices and expanders. It marks the ITCT valid, sets device type to SSP, stores the byte-swapped SAS address, records port id, and configures connection/loss timeouts.
- `clear_itct_v1_hw()` toggles `CFG_AGING_TIME_ITCT_REL_MSK`, delays briefly, clears the valid bit in the ITCT header, and returns success without waiting for a hardware completion interrupt.
- `prep_smp_v1_hw()` and `prep_ssp_v1_hw()` build delivery queue command headers for SMP and SSP. They populate port id, device id, command type, command frame length, response size, IPTT, command-table DMA, and status-buffer DMA.
- `prep_prd_sge_v1_hw()` writes hardware SGE entries from a Linux scatterlist and points the command header at the PRD table.
- `slot_complete_v1_hw()` consumes a completion entry, translates errors or protocol responses into `task_status_struct`, frees the slot, and invokes `task_done`.
- `slot_err_v1_hw()` maps hardware error bits to libsas status values such as `SAS_DATA_UNDERRUN`, `SAS_DATA_OVERRUN`, `SAS_PHY_DOWN`, `SAS_OPEN_REJECT`, `SAS_OPEN_TO`, `SAS_NAK_R_ERR`, and retry-triggering `SAS_QUEUE_FULL`.
- `hisi_sas_v1_hw` is the exported callback table for the shared core. It supplies init, firmware-info validation, ITCT management, SSP/SMP preparation, PHY control, delivery start, wide-port bitmap lookup, completion header size, and the SCSI host template.

## Control Flow

Probe enters through `hisi_sas_v1_probe()`, which calls the shared `hisi_sas_probe(pdev, &hisi_sas_v1_hw)`. The shared core then uses the v1 callback table.

Initialization runs through `hisi_sas_v1_init()`: `hw_init_v1_hw()` resets the controller, waits 100 ms, and calls `init_reg_v1_hw()`. It then installs IRQ handlers with `interrupt_init_v1_hw()` and unmasks/clears PHY interrupts with `interrupt_openall_v1_hw()`.

Reset first asserts per-PHY reset, waits for DMA TX/RX engines to become idle, waits for AXI idle, and then performs either an ACPI `_RST` or syscon/regmap reset and clock cycle. Failure to reach idle or complete reset returns an error to initialization.

Register initialization enables all configured delivery queues, sets global timing/coalescing/error registers, configures per-PHY link and timeout registers, writes delivery/completion queue DMA bases and depths, and writes ITCT, IOST, and breakpoint DMA addresses.

PHY bring-up is timer based. `phys_init_v1_hw()` masks selected channel interrupts and starts a one-second timer; `start_phys_v1_hw()` later unmasks and enables every PHY. `start_phy_v1_hw()` writes the SAS identify frame, configures PHY optimization and TX de-emphasis autonegotiation, then sets the PHY enable bit.

Command submission preparation happens through `prep_smp_v1_hw()` or `prep_ssp_v1_hw()`. After slots are queued by the shared core, `start_delivery_v1_hw()` walks the delivery list until the last ready slot and advances the hardware write pointer to expose all ready commands.

Completion handling is interrupt driven. `cq_interrupt_v1_hw()` acknowledges the output-queue interrupt, reads the hardware completion write pointer, iterates completion entries from the software read pointer, extracts IPTT, locates `hisi_hba->slot_info[idx]`, records the completion queue location in the slot, and calls `slot_complete_v1_hw()`. It then updates the completion queue read pointer register.

PHY interrupts are split into broadcast, phy-up, and abnormal handlers. `int_phyup_v1_hw()` reads the identify frame and link rate for SAS devices, fills libsas PHY state, marks the PHY attached, and notifies `HISI_PHYE_PHY_UP`. `int_bcast_v1_hw()` acknowledges broadcast-change and calls `hisi_sas_phy_bcast()`. `int_abnormal_v1_hw()` handles not-ready/down events and logs selected channel failures.

Fatal ECC and AXI interrupts panic on the detected fatal condition. Unlike v2, v1 does not schedule a controller reset work item for these paths.

## Dependencies

This file depends on the shared HISI SAS core through `hisi_sas.h` and callback contracts such as `struct hisi_hba`, `struct hisi_sas_slot`, `struct hisi_sas_device`, `struct hisi_sas_phy`, `hisi_sas_probe()`, `hisi_sas_remove()`, `hisi_sas_phy_enable()`, `hisi_sas_phy_down()`, `hisi_sas_notify_phy_event()`, `hisi_sas_phy_bcast()`, `hisi_sas_slot_task_free()`, and DMA address helper functions for slot memory.

It depends on libsas and SCSI mid-layer types and helpers including `sas_task`, `domain_device`, `sas_identify_frame`, `sas_ssp_task_response()`, `sas_task_abort()`, `sas_ata_device_link_abort()`, `Scsi_Host`, and the `scsi_host_template`.

It uses Linux platform, ACPI, regmap, IRQ, timer, spinlock, scatterlist, DMA, endian, and MMIO primitives. Reset requires either an ACPI `_RST` method or syscon/regmap reset and clock registers in `hisi_hba`.

## Integration Points

- Platform matching is supplied through OF compatible `"hisilicon,hip05-sas-v1"` and ACPI id `"HISI0161"`.
- `sht_v1_hw` integrates with SCSI/libsas using shared HISI SAS callbacks for device configuration, scan start/finish, device init, and host reset. It exposes the host sysfs group containing `dev_attr_phy_event_threshold`.
- The hardware callback table advertises `complete_hdr_size = sizeof(struct hisi_sas_complete_v1_hdr)`, allowing the shared allocator/core to size completion queues correctly.
- Firmware/firmware-node validation is handled by `check_fw_info_v1_hw()`, allowing 0 through 9 PHYs and 0 through 32 queues.
- Interrupt numbering is positional: per-PHY interrupts first, then completion queues, then two fatal interrupts. This layout must match the platform IRQ resources.
- Wide-port discovery reads `PHY_PORT_NUM_MA` and returns the PHY bitmap whose 4-bit port number matches the requested port id.

## Risks

- SATA/STP is unsupported in v1 command completion and error handling. Any accidental routing of SATA/STP work to this hardware table results in error logging and incomplete protocol handling.
- Fatal ECC and AXI handlers call `panic()`, so detected fatal memory or bus conditions bring down the system.
- `start_delivery_v1_hw()` assumes its caller holds the delivery queue lock. Violating that contract risks list and write-pointer races.
- Completion handling extracts IPTT directly from hardware completion data and indexes `slot_info` without local range validation. Correctness depends on valid hardware completions and slot-index allocation.
- Reset and initialization are strongly dependent on ACPI or regmap reset availability. If neither exists, hardware init fails with `-EINVAL`.
- PHY bring-up is delayed by a timer and interrupt masks are changed in stages, so ordering errors around PHY enable or interrupt masking can cause missed link events.
- `clear_itct_v1_hw()` clears the software valid bit after toggling an aging register, without a v2-style completion wait; stale hardware state would be harder to detect here.

## Test and Build Signals

- Build coverage should include this driver with the shared HISI SAS core and kernel SCSI/libsas dependencies enabled. The file requires definitions from `hisi_sas.h` and Linux kernel headers; it is not standalone-compilable.
- Probe-time validation failures are visible through `check_fw_info_v1_hw()` errors for invalid PHY or queue counts.
- Runtime init failures are signaled by `hisi_sas_v1_init()` returning reset or IRQ-request errors and by device log messages from `hw_init_v1_hw()` / `interrupt_init_v1_hw()`.
- Link bring-up can be validated through `phyup: phy%d link_rate=%d` logs, `HISI_PHYE_PHY_UP` notifications, and populated libsas identify data.
- Completion-path testing should exercise SSP success, SMP success, invalid DQE completion, error-record completion, and retry-triggering errors that set `slot->abort`.
- Fault-injection or hardware diagnostics for ECC/AXI events should account for `panic()` behavior in fatal handlers.
