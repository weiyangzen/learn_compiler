# Research: sources/linux/drivers/scsi/mpt3sas/mpt3sas_base.h

## Purpose

`mpt3sas_base.h` is the shared contract for the Linux `mpt3sas`/`mpt2sas` Fusion MPT SAS driver subset. It centralizes driver version identifiers, firmware and hardware limits, logging helpers, per-device and per-adapter state structures, callback function pointer types, and prototypes for the base, SCSI host, config, control, transport, trigger, debugfs, and WarpDrive integration APIs.

The file does not implement driver behavior beyond small reference-counting helpers and a PCIe-device type predicate. Its main role is to keep the rest of the driver using one consistent vocabulary for IOC adapters, request frames, reply queues, SAS/PCIe/RAID devices, firmware config pages, diagnostic buffers, and reset/event plumbing.

## Important APIs/Data Structures

- Driver identity and sizing macros define `MPT3SAS_DRIVER_NAME`, `MPT3SAS_DRIVER_VERSION`, MPT2 equivalents, SGE depths, queue depths, host page size, callback count, invalid device handle values, internal command counts, NVMe PRP constants, and timeout constants used by driver modules.
- Logging macros `ioc_err`, `ioc_notice`, `ioc_warn`, and `ioc_info` prefix kernel log messages with `ioc->name`, making the adapter object part of every important diagnostic.
- `struct MPT3SAS_TARGET` and `struct MPT3SAS_DEVICE` are private SCSI target/device hostdata containers. They connect Linux SCSI objects to driver handles, SAS addresses, RAID volume state, PCIe device state, target flags, LUN metadata, queue behavior, deletion state, and SATA pass-through workaround state.
- `struct _internal_cmd` is the common command-tracking object for internal firmware requests. It carries a mutex, completion, reply/sense buffers, status flags such as `MPT3_CMD_PENDING` and `MPT3_CMD_REPLY_VALID`, and the active SMID.
- `struct _sas_device`, `struct _pcie_device`, and `struct _raid_device` model discovered end devices and volumes. SAS and PCIe devices use `kref` lifetimes via `sas_device_get/put` and `pcie_device_get/put`; RAID devices track WWID, handle, volume type, physical disk handles, and direct I/O metadata.
- `struct _sas_port`, `struct _sas_phy`, `struct _sas_node`, `struct _enclosure_node`, `struct virtual_phy`, and `struct hba_port` represent SAS transport topology, wide/narrow HBA ports, expanders, phys, enclosures, and virtual SES phys.
- Request/reply infrastructure is described by `struct pcie_sg_list`, `struct chain_tracker`, `struct chain_lookup`, `struct scsiio_tracker`, `struct request_tracker`, `struct adapter_reply_queue`, and `struct io_uring_poll_queue`.
- Function pointer typedefs abstract hardware-generation differences: SGE builders (`MPT_ADD_SGE`, `MPT_BUILD_SG_SCMD`, `MPT_BUILD_SG`, `MPT_BUILD_ZERO_LEN_SGE`), NVMe PRP construction (`NVME_BUILD_PRP`), descriptor posting (`PUT_SMID_IO_FP_HIP`, `PUT_SMID_DEFAULT`), register reads (`BASE_READ_REG`), interrupt mapping (`GET_MSIX_INDEX`), command flushing, and completion callbacks (`MPT_CALLBACK`).
- `struct mpt3sas_facts` and `struct mpt3sas_port_facts` store endian-converted IOC and port capabilities returned by firmware.
- `struct MPT3SAS_ADAPTER` is the central per-controller state object. It aggregates PCI and SCSI host identity, mapped registers, workqueues, reset and recovery flags, MSI-X/reply queues, callback indexes, internal command slots, SG/PRP builders, event masks and logs, static config pages, SAS/PCIe/RAID topology lists and locks, target ID allocation, config-page DMA buffers, request/reply/sense/chain pools, diagnostic buffers and triggers, debugfs roots, descriptor-posting functions, high-IOPS and io_uring polling state, and multipath port tables.
- Exported prototypes group the driver subsystems: base attach/detach/resource/reset/SMID/reply/fault APIs, SCSI host lookup and task-management APIs, config-page accessors, control IOCTL/sysfs/event APIs, SAS transport APIs, diagnostic trigger APIs, WarpDrive direct I/O APIs, and debugfs APIs.

## Control Flow

This header defines the cross-module control-flow shape rather than executing it directly:

1. A PCI probe path allocates and fills `struct MPT3SAS_ADAPTER`, then uses base APIs such as `mpt3sas_base_attach`, `mpt3sas_base_map_resources`, callback registration, and port enable routines.
2. Runtime SCSI I/O paths allocate SMIDs through base APIs, build SGEs or PRPs through the generation-specific function pointers, post descriptors through `put_smid_*`, and receive completions through registered `MPT_CALLBACK` handlers.
3. Internal command paths use the shared `_internal_cmd` pattern: a subsystem owns a command slot, posts a firmware request, waits on `done`, and inspects `status`, `reply`, and `smid`.
4. Discovery and event paths populate `sas_hba`, expander, enclosure, SAS device, PCIe device, RAID device, and HBA port lists under the locks declared in `MPT3SAS_ADAPTER`.
5. Reset and fault paths share adapter flags, workqueues, command flush hooks, fault reporting helpers, and reset functions declared here.
6. Config-page users call the `mpt3sas_config_*` prototypes declared in this header; those functions use `ioc->config_cmds`, `ioc->config_page`, and the base SMID/reply helpers from the same contract.

The inline helpers are simple: `sas_device_get/put` and `pcie_device_get/put` adjust `kref` counts and free their container at zero; `mpt3sas_scsih_is_pcie_scsi_device` masks `device_info` and compares it with `MPI26_PCIE_DEVINFO_SCSI`.

## Dependencies

- MPI firmware interface headers under `mpi/` provide the request, reply, config-page, RAID, SAS, PCIe, image, and tool structure definitions used throughout the file.
- Linux SCSI headers provide `struct scsi_cmnd`, `struct scsi_device`, `struct scsi_target`, `struct Scsi_Host`, queueing definitions, transport-SAS objects, and error-handling types.
- Linux PCI, polling, IRQ polling, DMA, list, lock, workqueue, completion, kref, debugfs, and endian facilities are required through included headers or types consumed by this header.
- Local driver headers `mpt3sas_debug.h`, `mpt3sas_trigger_diag.h`, and `mpt3sas_trigger_pages.h` supply debug macros and trigger structures used by adapter diagnostics.

## Integration Points

- `mpt3sas_config.c` includes this header and depends on `struct MPT3SAS_ADAPTER`, `struct _internal_cmd`, status flags, SGE builder callbacks, reset helpers, SMID helpers, and config accessor prototypes.
- Base implementation files implement most `mpt3sas_base_*` prototypes and initialize the adapter fields and function pointers that other modules rely on.
- SCSI-host code consumes the target/device/RAID topology structures and implements the `mpt3sas_scsih_*` prototypes.
- Transport code consumes `_sas_node`, `_sas_phy`, `_sas_port`, `hba_port`, and SAS transport templates to mirror firmware topology into the Linux SAS transport class.
- Control and debugfs code consumes diagnostic buffers, event logs, adapter lists, host attribute groups, and IOCTL/sysfs reset synchronization fields.
- Firmware trigger code uses the trigger structures embedded in `MPT3SAS_ADAPTER` and the driver-trigger config accessors declared here.

## Risks

- `struct MPT3SAS_ADAPTER` is a large shared mutable state object; incorrect lock selection around its lists, flags, DMA pools, or command slots can produce races, use-after-free bugs, or firmware command corruption.
- Many fields encode firmware ABI details, queue sizes, endian-converted facts, and DMA addresses. Layout or type mistakes can break hardware communication rather than failing locally.
- The file mixes MPT2, MPT3, SAS 3.5, PCIe/NVMe, WarpDrive, diagnostic, and vendor-branding concepts. Changes to common macros or flags can have broad cross-generation effects.
- Reference-count helpers free only the container object. Callers must release nested allocations such as PCIe serial strings or transport objects elsewhere.
- Several APIs use raw handles, page-address forms, and `void *` buffers, so compile-time type checking is limited at subsystem boundaries.
- `MPT3SAS_COREDUMP_LOOP_DONE` is defined twice with the same value; harmless as written, but it signals that macro churn in this header needs care.

## Test/Build Signals

- This header should be validated primarily by compiling all driver objects that include it. Useful signals are absence of type, prototype, macro redefinition, and incompatible-pointer warnings.
- Runtime smoke signals for consumers include successful adapter attach, IOC facts retrieval, port enable, config-page reads, discovery of SAS/PCIe/RAID devices, MSI-X reply queue setup, and clean reset recovery.
- Debug signals include coherent `ioc->name` prefixes in logs, `MPT_DEBUG_CONFIG` output from config users, and stable debugfs/control paths.
- Static-analysis focus should include lock coverage for adapter lists, endian conversions around firmware data, DMA address lifetimes, and reference-count ownership for SAS/PCIe devices.
