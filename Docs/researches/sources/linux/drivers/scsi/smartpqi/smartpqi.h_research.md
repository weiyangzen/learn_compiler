# Research: sources/linux/drivers/scsi/smartpqi/smartpqi.h

## Purpose

`smartpqi.h` is the central private interface and hardware/protocol contract for the Microchip PQI storage controller driver. It defines PQI and SIS register layouts, request and response IU formats, queue structures, controller state, device state, event and task-management records, RAID-map formats, CISS/BMIC command payloads, constants, status codes, and cross-file function prototypes used by the smartpqi implementation.

The header is packed around hardware-visible structures, so many definitions are byte-exact protocol layouts shared with controller firmware.

## Important APIs/data structures

- Register layouts: `struct pqi_device_registers` describes the PQI spec device-register area; `struct pqi_ctrl_registers` overlays Microchip BAR0 registers, including SIS doorbells/mailboxes and the PQI register block at `PQI_DEVICE_REGISTERS_OFFSET`.
- Request/response IUs: `pqi_iu_header`, `pqi_general_admin_request/response`, `pqi_raid_path_request`, `pqi_aio_path_request`, `pqi_aio_r1_path_request`, `pqi_aio_r56_path_request`, `pqi_io_response`, `pqi_general_management_request`, task-management, event, and vendor-general IUs define the firmware command protocol.
- Scatter-gather: `struct pqi_sg_descriptor` plus flags `CISS_SG_LAST` and `CISS_SG_CHAIN` represent host memory descriptors embedded in IUs or chain buffers.
- Queue state: `pqi_admin_queues_aligned`, `pqi_admin_queues`, `pqi_queue_group`, and `pqi_event_queue` track admin, operational inbound/outbound, and event queue memory, producer/consumer indexes, locks, and interrupt affinity.
- Controller/device state: `struct pqi_ctrl_info` is the main HBA object, containing PCI/MMIO pointers, queue capabilities, DMA buffers, IRQ mode, SCSI host pointer, feature flags, locks, works, heartbeat/offline state, OFA/control-log memory, and removal state. `struct pqi_scsi_dev` represents logical or physical devices, including LUN ID, WWID, SAS address, queue depth, RAID bypass/map state, volume status, target/lun identifiers, and flags.
- Per-request state: `struct pqi_io_request` tracks request pool index, refcount, completion callback, SCSI command, IU pointer, error info, chain buffer, queue group, and list linkage.
- Transport and helper prototypes: SAS transport hooks include `pqi_sas_smp_handler`, `pqi_add_sas_host`, `pqi_delete_sas_host`, `pqi_add_sas_device`, `pqi_remove_sas_device`, `pqi_find_device_by_sas_rphy`, `pqi_csmi_smp_passthru`, and external `pqi_sas_transport_functions`. `shost_to_hba` maps `Scsi_Host` private data to `pqi_ctrl_info`.

## Control flow

This header does not execute control flow, but it defines the data shapes used by the driver's control paths. Startup code can use SIS registers in `pqi_ctrl_registers`, transition to PQI mode, read `pqi_device_registers`, create admin and operational queues using general admin IUs, then store queue and capability results in `pqi_ctrl_info`.

I/O paths choose between `RAID_PATH` and `AIO_PATH`, populate the appropriate IU (`pqi_raid_path_request`, `pqi_aio_path_request`, or RAID-bypass variants), attach SG descriptors, post to a queue group, and complete through response IU types/status codes into `pqi_io_request` and SCSI command completion.

Discovery and management paths use CISS report-logical/report-physical structures, RAID maps, BMIC identify/sense/flush structures, and VPD status structures to populate `pqi_scsi_dev` instances and update controller/device capabilities. Event paths use `pqi_event_queue`, `pqi_event_response`, `pqi_event_acknowledge_request`, `pqi_event`, and controller work items to process hotplug, hardware, physical/logical device, OFA, and AIO state/config changes.

Reset/offline paths use `pqi_ctrl_shutdown_reason`, soft-reset config-table structures, `union pqi_reset_register`, heartbeat fields, timers, and `ctrl_offline_work` to quiesce or mark the controller offline.

## Dependencies

The header includes `<linux/io-64-nonatomic-lo-hi.h>`, `<scsi/scsi_host.h>`, and `<linux/bsg-lib.h>`. Its structures depend on kernel types such as endian-qualified integers, `struct pci_dev`, `struct Scsi_Host`, `struct scsi_cmnd`, `struct device`, DMA addresses, `atomic_t`, locks, mutexes, semaphores, wait queues, timers, work structs, list heads, and SAS transport types.

It is coupled to PQI, SOP, CISS, BMIC, and Microchip firmware-specific ABIs. The `#pragma pack(1)` near the top makes layout and alignment a global concern for the header contents.

## Integration points

Within the smartpqi driver, this header is shared by the implementation objects listed in the Makefile: initialization/core logic, SIS-mode logic, and SAS transport logic. It integrates with PCI/MMIO through controller register structs, with the SCSI midlayer through `Scsi_Host`, `scsi_cmnd`, and device queue-depth fields, with the SAS transport through exported function prototypes and `sas_function_template`, and with block/SCSI completion through `pqi_io_request`.

Firmware integration is the largest surface: constants define IU type values, admin function codes, response codes, CISS command statuses, event types, reset types, feature bits, queue sizing/alignment, maximum transfer sizes, and device addressing conventions. User-visible or management-facing integration appears in CSMI SMP passthrough, BSG job handling, RAID attributes, SAS rphy lookup, and VPD/logical volume status definitions.

## Risks

Structure layout changes are high risk because many types are hardware or firmware ABI. Adding padding, changing field order, removing `__le*` annotations, or altering packing can break MMIO/register access, DMA IUs, config-table parsing, RAID maps, and BMIC/CISS commands.

`pqi_ctrl_info` centralizes many concurrency domains: scan and LUN reset mutexes, SCSI device list spinlock, request blocking counters and wait queue, heartbeat timer, offline work, event work, OFA work, and removal state. Implementation code using these fields must preserve locking and state-transition ordering.

Queue and request sizing constants protect firmware and driver resource limits. Incorrect values for max SG descriptors, reserved I/O slots, queue element lengths, interrupt vector limits, or transfer sizes can cause request overruns, invalid queue creation, or starvation of reserved management requests.

Endianness is explicit in hardware-facing structures. Code reading or writing `__le16`, `__le32`, and `__le64` fields must use proper conversion. Bitfields in packed structures are sensitive to compiler/layout assumptions and should not be casually moved across protocol boundaries.

The header has broad blast radius: nearly any change can affect all smartpqi object files and both normal I/O and management paths.

## Test/build signals

Build signals include successful compilation of all smartpqi objects with this header, no sparse/endian warnings around new users, and no structure redefinition or missing-type errors under `CONFIG_SCSI_SMARTPQI=y/m`. Runtime validation should cover controller probe, SIS-to-PQI transition, admin queue creation, operational queue creation, interrupt mode selection, SCSI device discovery, RAID and AIO I/O, RAID-bypass paths, task management/LUN reset, event acknowledgement, heartbeat/offline handling, SAS transport registration, CSMI SMP passthrough, and clean removal.

For layout-sensitive changes, useful checks include compile-time size/offset assertions in implementation code, firmware command success for admin/report-device-capability IUs, and absence of controller shutdown reasons such as invalid request IDs, PI out of range, unexpected IU type, or heartbeat failure.

