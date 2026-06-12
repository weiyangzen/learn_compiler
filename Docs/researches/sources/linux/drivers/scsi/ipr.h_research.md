# Research: sources/linux/drivers/scsi/ipr.h

## Purpose

`ipr.h` is the central interface and data-layout header for the IBM Power Linux RAID adapter SCSI driver. It defines the driver identity (`IPR_DRIVER_VERSION` 2.6.4), supported PCI/subsystem IDs, adapter command opcodes, IOASC status codes, timeouts, queue limits, interrupt bits, dump constants, and the packed hardware/firmware structures used to communicate with the IOA.

The file is not an implementation unit; it is a contract between the driver C code, Linux SCSI/PCI/DMA infrastructure, and the adapter firmware. Most definitions are packed and explicitly aligned because they describe DMA-visible control blocks, status areas, host resource control blocks, configuration tables, and dump records.

## Important APIs/Data Structures

- `struct ipr_res_addr`, `struct ipr_std_inq_data`, `struct ipr_vpd`, `struct ipr_ext_vpd`, and `struct ipr_ext_vpd64` model SCSI inquiry, VPD, WWID, and physical location data. Helper macros such as `IPR_GET_PHYS_LOC`, `IPR_STD_INQ_PERI_DEV_TYPE`, `IPR_IS_DASD_DEVICE`, and `IPR_IS_SES_DEVICE` classify devices from inquiry bytes.
- `struct ipr_config_table`, `struct ipr_config_table64`, and their entry/header variants represent SIS32 and SIS64 adapter configuration tables. The 64-bit version expands target/LUN addressing, resource paths, and WWN fields; the wrapper union lets callers carry either entry type.
- `struct ipr_hrr_queue` is the host request/response queue state. It tracks DMA memory for response handles, current/start/end pointers, free and pending command lists, queue locks, toggle bits, command-id ranges, interrupt permissions, IOA liveness flags, and `irq_poll` integration.
- `struct ipr_cmd_pkt`, `struct ipr_ioadl_desc`, `struct ipr_ioadl64_desc`, and `struct ipr_ioarcb` define the request path: command packet fields, SCSI/IOA/HCAM request types, CDB bytes, data direction flags, scatter/gather descriptors, and IOARCB host/status DMA addresses.
- `struct ipr_ioasa`, `struct ipr_ioasa64`, and `struct ipr_ioasa_hdr` define the status path. They carry IOASC status, residual length, failed resource information, status-specific fields, optional auto sense, and SIS64 resource-path extensions.
- `struct ipr_hcam`, `struct ipr_hostrcb`, and the many `ipr_hostrcb_*` overlay structures define host-controlled async notifications for config changes, error logs, array data, fabric/path state, and raw error payloads.
- `struct ipr_resource_entry` is the in-memory representation of a discovered resource. It stores classification bits, bus/target/LUN or SIS64 path identifiers, queueing model, inquiry data, resource handle, device IDs, `struct scsi_device *`, and list membership.
- `struct ipr_ioa_cfg` is the per-controller state hub. It owns reset/bringdown flags, trace/config/resource tables, HCAM queues, HRR queues, bus attributes, chip config, MMIO register mappings, PCI/SCSI objects, workqueues, wait queues, dump state, VPD buffers, DMA pools, command arrays, MSI/MSI-X vector metadata, and polling weight.
- `struct ipr_cmnd` is the per-command object. It embeds the IOARCB, IOADL array, IOASA, Linux list/completion/timer/work state, SCSI command pointer, callback function pointers (`fast_done`, `done`, `job_step`, `job_step_failed`), DMA bookkeeping, sibling pointer, command index, and command-specific union storage.
- Dump-related types (`struct ipr_sdt`, `struct ipr_dump_header`, `struct ipr_driver_dump`, `struct ipr_ioa_dump`, `struct ipr_dump`) describe driver and IOA dump collection, including smart dump table entries, trace dumps, location/version metadata, and kref-managed dump ownership.
- Inline helpers form small APIs for classification: `ipr_is_ioa_resource`, `ipr_is_af_dasd_device`, `ipr_is_vset_device`, `ipr_is_gscsi`, `ipr_is_scsi_disk`, `ipr_is_gata`, `ipr_is_naca_model`, `ipr_is_device`, and `ipr_sdt_is_fmt2`.

## Control Flow

The header implies the driver's major flows through state and callback fields rather than implementing them directly.

1. Controller discovery chooses an `ipr_chip_t`/`ipr_chip_cfg_t`, maps MMIO register offsets into `struct ipr_interrupts`, initializes `struct ipr_ioa_cfg`, allocates command blocks from `ipr_cmd_pool`, and prepares HRR queues and HCAM buffers.
2. Configuration discovery issues adapter commands such as `IPR_QUERY_IOA_CONFIG`, receives an SIS32 or SIS64 configuration table, converts entries into `ipr_resource_entry` objects, and adds/removes resources through the free/used resource queues and SCSI mid-layer pointers.
3. Normal I/O allocates an `ipr_cmnd`, fills `ipr_ioarcb` and `ipr_cmd_pkt`, maps scatter/gather data into `ipr_ioadl_desc` or `ipr_ioadl64_desc`, posts the command to the adapter, and later consumes an HRR queue response that points back to the command.
4. Completion handling reads `ipr_ioasa` or `ipr_ioasa64`, decodes IOASC fields, may copy auto-sense data, updates trace entries, and invokes the command's completion callbacks.
5. Error handling and reset flows are driven by IOASC constants, interrupt bits, timeout macros, and `ipr_cmnd` job-step callbacks. `ipr_ioa_cfg` tracks reset/reload state, bringdown state, blocked SCSI state, retry counts, and wait queues.
6. Async notifications are represented by `ipr_hostrcb`/`ipr_hcam`. HCAM commands receive config-change or log-data overlays, classify whether an event targets a device through `ipr_is_device`, and queue/report host resource control blocks.
7. Dump collection moves through `enum ipr_sdt_state` (`INACTIVE`, `WAIT_FOR_DUMP`, `GET_DUMP`, `READ_DUMP`, `ABORT_DUMP`, `DUMP_OBTAINED`) using SDT structures and dump headers to collect adapter and driver state.

## Dependencies

- Linux kernel base types and facilities: `linux/types.h`, `linux/completion.h`, `linux/list.h`, `linux/kref.h`, `linux/irq_poll.h`, `linux/unaligned.h`.
- Linux SCSI interfaces: `scsi/scsi.h` for device type constants such as `TYPE_DISK` and `TYPE_ENCLOSURE`, and `scsi/scsi_cmnd.h` for `struct scsi_cmnd`, `struct scsi_device`, SCSI LUNs, and sense-buffer sizing.
- Kernel DMA and PCI concepts are used throughout via `dma_addr_t`, `struct pci_dev`, `struct dma_pool`, `struct scatterlist`, and `void __iomem *` MMIO pointers.
- Kernel synchronization and deferred execution types appear in owned state: spinlocks, atomics, completions, timers, work structs, workqueues, and wait queues.
- Endianness conversion and big-endian storage are fundamental: adapter-visible fields use `__be16`, `__be32`, and `__be64`, and macros such as `IPR_IOADL_GET_FLAGS` expect `be32_to_cpu`.
- Optional build features `CONFIG_SCSI_IPR_TRACE` and `CONFIG_SCSI_IPR_DUMP` switch sysfs binary-file creation/removal helpers between real calls and no-op/stub behavior.

## Integration Points

- SCSI mid-layer: `struct ipr_ioa_cfg` owns `struct Scsi_Host *`, each `ipr_resource_entry` may bind to `struct scsi_device *`, and `ipr_cmnd` wraps `struct scsi_cmnd *`.
- PCI/MMIO layer: chip IDs, subsystem IDs, register-offset tables, endian-swap register handling, interrupt mask/sense/clear registers, mailbox addresses, BIST method selection, and reset flags connect the header to PCI probe and adapter reset code.
- DMA mapping: IOARCBs, IOASAs, IOADLs, config tables, VPD buffers, hostrcbs, HRR queues, sense buffers, and command lists all carry DMA addresses that must match the packed adapter layout.
- Interrupt and polling paths: HRR queue state includes interrupt permission flags and `irq_poll`, while interrupt bit definitions distinguish operational updates, errors, mailbox stability, reset alerts, and MMIO errors.
- Sysfs/debugging: trace and dump macros integrate with sysfs binary attributes when their config options are enabled. Logging macros route driver, resource, and HCAM messages through `printk`, `dev_err`, and formatted resource paths.
- Firmware/service commands: command opcodes cover cancel, query resource/config, reset device, identify host response queue, HCAM, supported devices, shutdown, write-buffer firmware download, and IOA service actions.

## Risks

- Packed DMA ABI fragility is high. Many structs use `__attribute__((packed, aligned(...)))`; changing field order, type width, alignment, or flexible-array placement can break firmware communication.
- SIS32 and SIS64 paths coexist in unions and parallel structures. Callers must choose the correct config/status/HCAM layout based on `ioa_cfg->sis64`; mixing layouts would corrupt device addressing or error reporting.
- Endianness mistakes are easy. Most adapter-visible fields are big-endian, while in-memory state uses native integers. Any missing conversion around IOASC, handles, lengths, paths, or IOADL flags can produce subtle failures.
- Several macros depend on variables outside their parameter list, such as timeout macros using `ipr_fastfail` and command-count macros using `ioa_cfg`. This makes call-site context important and can surprise refactors.
- Resource identity has multiple encodings: bus/target/LUN, resource handle, device ID, WWN, SCSI LUN, and SIS64 resource path. Incorrect translation can attach errors or devices to the wrong target.
- Bitfield state in `ipr_ioa_cfg`, `ipr_resource_entry`, and `ipr_hrr_queue` compresses many lifecycle flags. Reset, bringdown, queue blocking, and removal paths must coordinate these flags under the intended locks.
- Inline `writeq` fallback writes high 32 bits before low 32 bits. That order is part of this driver's local fallback and should not be generalized without checking adapter expectations.

## Test/Build Signals

- A basic build signal is successful compilation of the `ipr` SCSI driver with this header included, because it validates struct declarations, macro references, conditional trace/dump helpers, and kernel API availability.
- Enable/disable `CONFIG_SCSI_IPR_TRACE` and `CONFIG_SCSI_IPR_DUMP` to ensure both sysfs helper paths compile: real `sysfs_create_bin_file`/`sysfs_remove_bin_file` calls and stub/no-op macro expansions.
- Build coverage should include both SIS32 and SIS64 code paths, because the header provides parallel request/status/config/error layouts and resource classifiers for both.
- Runtime signals should include adapter probe, config-table discovery, SCSI device add/remove, normal command completion, command timeout/cancel, device reset, IOA reset/reload, HCAM config-change handling, error-log HCAM handling, and dump collection.
- Static checks should pay special attention to endian annotations, DMA address width, packed-struct alignment, flexible-array bounds, and format strings in logging macros.
- Since this file contains no standalone executable tests, validation depends on downstream C files compiling against the declared ABI and on hardware or emulation exercising command, interrupt, reset, and async-notification paths.
