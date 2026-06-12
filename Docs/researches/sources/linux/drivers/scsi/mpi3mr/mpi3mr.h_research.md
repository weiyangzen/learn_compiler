# Research: sources/linux/drivers/scsi/mpi3mr/mpi3mr.h

## Purpose
Provides the main internal contract for the Broadcom MPI3 storage controller driver. It pulls in Linux block/SCSI/PCI/SAS transport headers, MPI protocol headers, UAPI BSG definitions, and debug helpers; defines driver identity, limits, timeouts, reset reasons, state flags, queue sizing, diagnostic-buffer policy, and BSG transfer limits; declares the central adapter, target, queue, diagnostic, event, and command-tracking structures; and exposes cross-file helper prototypes.

## Important APIs/Data Structures
Core driver-wide definitions include `MPI3MR_DRIVER_VERSION`, queue depths and frame sizes, reserved host tags, reset and admin command timeouts, command state bits, max transfer sizes, diagnostic buffer defaults, HDB trigger types, IOCTL SGE limits, and `enum mpi3mr_iocstate`, `enum mpi3mr_reset_reason`, and `enum queue_type`.

Important structures are `struct mpi3mr_ioc_facts` for host-endian firmware facts, `struct op_req_qinfo` and `struct op_reply_qinfo` for operational queues, `struct mpi3mr_intr_info` for MSI-X/queue binding, `struct mpi3mr_throttle_group_info` for large-I/O throttling, SAS topology structures (`mpi3mr_hba_port`, `mpi3mr_sas_port`, `mpi3mr_sas_phy`, `mpi3mr_sas_node`, `mpi3mr_enclosure_node`), target structures (`tgt_dev_sas_sata`, `tgt_dev_pcie`, `tgt_dev_vd`, `mpi3mr_tgt_dev`, SCSI target/device private data), `struct mpi3mr_drv_cmd` for synchronous/asynchronous internal command state, `struct diag_buffer_desc`, DMA/chain descriptors, `struct scmd_priv`, `struct mpi3mr_fwevt`, delayed command nodes, and the central `struct mpi3mr_ioc`.

Inline APIs `mpi3mr_tgtdev_get`, `mpi3mr_free_tgtdev`, and `mpi3mr_tgtdev_put` wrap target-device krefs. External prototypes cover resource setup/cleanup, IOC init/reinit/cleanup, queue posting, SGE construction, reply/sense handling, event processing, watchdogs, reset, task management, BSG init/exit, PEL, config page reads/writes, SAS transport refresh/add/remove, command flushing, diagnostic buffer allocation/post/release/trigger handling, and sysfs attribute groups.

## Control Flow
As a header, this file does not implement the driver flow, but it defines the state machine and call graph boundaries. Probe/initialization code allocates `struct mpi3mr_ioc`, sets resources and queues, initializes command trackers, reads IOC facts into `mpi3mr_ioc_facts`, enables the port, starts watchdog/event workers, registers SCSI/SAS transport and BSG surfaces, and exposes host/device attributes. I/O paths use `scmd_priv`, operational request/reply queues, chain buffers, sense/reply pools, target private data, and throttling state. Admin and management paths serialize through `mpi3mr_drv_cmd` instances and reserved host tags.

Reset and recovery flow is represented by reset reason values, IOC state flags, reset mutex/waitqueue fields, delayed device-removal/event-ack lists, host-I/O flush fields, and prototypes for reset, watchdog, event, and command-flush helpers. Diagnostic-buffer flow is represented by HDB descriptors, trigger flags, driver page 2 cache, and helper prototypes used by BSG and event paths.

## Dependencies
Depends on Linux block multi-queue, DMA pools, PCI/AER, interrupts, workqueues, misc/poll/uaccess, SCSI midlayer, SCSI transport SAS, UAPI `scsi_bsg_mpi3mr.h`, and all MPI protocol headers in this directory. It also depends on `mpi3mr_debug.h` macros for logging and dump helpers.

## Integration Points
Every mpi3mr implementation file uses this header as the shared internal API. `mpi3mr_app.c` uses BSG-related limits, `mpi3mr_buf_map`, `diag_buffer_desc`, trigger fields, `mpi3mr_drv_cmd`, target-device references, the global adapter list, and sysfs group exports. SAS transport code uses the SAS node/port/phy/target structures and config prototypes. Firmware/OS code uses IOC, queue, reply, reset, event, and DMA-pool fields.

The exported attribute group pointers `mpi3mr_host_groups` and `mpi3mr_dev_groups` integrate with the SCSI host/device registration. `mpi3mr_transport_functions` and `mpi3mr_transport_template` integrate with Linux SAS transport. BSG init/exit hooks integrate the driver with `bsg-lib` through `mpi3mr_app.c`.

## Risks
`struct mpi3mr_ioc` is a large shared state object touched by interrupts, workqueues, reset paths, SCSI I/O, BSG requests, and sysfs. Locking boundaries are critical: queue locks, target-device locks, firmware-event locks, reset mutex/waitqueue, trigger lock, and command mutexes must match the fields they protect. Reserved host tags and command trackers must remain unique or completions can be delivered to the wrong waiter.

The target and SAS topology structures mix firmware identifiers, Linux transport objects, and krefs. Lifetime mistakes can produce stale sysfs/SAS references or use-after-free bugs. Diagnostic buffers and IOCTL DMA pools are firmware-visible DMA memory, so size, alignment, and reset-state fields must remain consistent. BSG transfer limits and SGE counts protect preallocated DMA descriptors; loosening them without resizing pools risks overflow.

## Test/Build Signals
Compile the mpi3mr driver as part of the SCSI subsystem with SAS transport and BSG UAPI available. Runtime coverage should include probe/remove, suspend/resume or reinit, normal SCSI I/O, queue full handling, task management, resets from multiple reasons, event processing and acknowledgements, SAS topology refresh, BSG driver and passthrough commands, sysfs host/device attributes, PEL handling, diagnostic buffer trigger/release/repost, and PCI error recovery. Lockdep, KASAN, DMA API debugging, and sparse endian checks are valuable for this header’s consumers.
