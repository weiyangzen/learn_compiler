# Research: sources/linux/drivers/scsi/vmw_pvscsi.c

## Purpose
`vmw_pvscsi.c` is the VMware paravirtual SCSI HBA driver. It registers a PCI driver for VMware PVSCSI devices, allocates shared request/completion/message rings, translates Linux SCSI commands into PVSCSI request descriptors, handles completions and device messages, and implements SCSI error recovery.

## Important APIs/Data Structures
- `struct pvscsi_adapter` is host-private state: MMIO base, revision, message/threshold feature flags, hardware lock, message workqueue, ring pointers and DMA addresses, PCI/Scsi host pointers, command pool, and context map.
- `struct pvscsi_ctx` maps one outstanding SCSI command to a nonzero ring context ID and tracks DMA mappings for data, sense, scatterlist page, and abort completion.
- `struct pvscsi_sg_list` is one page of PVSCSI scatter-gather elements.
- `pvscsi_template` registers SCSI callbacks for queueing, queue-depth changes, abort, device reset, bus reset, host reset, and host info reporting.
- Ring management helpers include `pvscsi_allocate_rings()`, `pvscsi_setup_all_rings()`, `pvscsi_queue_ring()`, `pvscsi_process_completion_ring()`, and `pvscsi_process_msg_ring()`.
- Hardware command helpers include adapter, bus, device reset, abort command, config command, interrupt mask/unmask, and request-kick functions.

## Control Flow
Probe enables the PCI device, selects a DMA mask, requests regions, maps a suitable MMIO BAR, queries maximum targets with `PVSCSI_CMD_CONFIG`, sets ring-page defaults, allocates a `Scsi_Host`, resets the adapter, detects message-ring support, allocates coherent rings, sets up rings in the device, builds the context pool and per-context scatterlist pages, allocates one interrupt vector, configures optional request coalescing, requests the IRQ, registers the SCSI host, unmasks interrupts, and scans the host.

Normal I/O enters `pvscsi_queue_lck()`. Under `hw_lock`, the driver acquires a free context, fills the next request descriptor with target/lun/CDB/tag/direction/sense DMA address/data DMA address, advances `reqProdIdx`, drops the lock, and kicks either the read/write or non-read/write doorbell. The interrupt path processes completion descriptors, translates host and SCSI status into `cmd->result`, sets residuals, unmaps buffers, releases the context, and calls `scsi_done()`.

Abort handling first drains completions, finds the command context, marks it with an on-stack completion, issues `PVSCSI_CMD_ABORT_CMD`, waits up to two seconds for the normal completion path to signal the abort, then completes the command with `DID_ABORT`. Host reset disables message processing, flushes message work, kicks pending requests, resets the adapter, drains completions, completes remaining commands with reset, reinitializes rings, and unmasks interrupts.

## Dependencies
- Linux PCI, IRQ vector allocation, DMA coherent/mapping APIs, workqueues, spinlocks, module parameters, and SCSI mid-layer APIs.
- Local protocol definitions in `vmw_pvscsi.h`.
- SCSI constants for CDB opcodes, status bytes, queue tags, sense buffer size, and host result codes.
- PVSCSI hardware/MMIO command interface exposed by VMware virtual hardware.

## Integration Points
- PCI ID table matches VMware device ID `PCI_DEVICE_ID_VMWARE_PVSCSI`.
- `pvscsi_pci_driver` provides probe, remove, and shutdown callbacks.
- Message ring work calls `scsi_add_device()` and `scsi_remove_device()` for guest-visible hotplug.
- `scsi_add_host()`, `scsi_scan_host()`, `scsi_remove_host()`, and `scsi_host_put()` manage SCSI host lifetime.
- Module parameters tune ring pages, message ring pages, command depth, MSI/MSI-X use, message-ring use, and request-threshold coalescing.

## Risks
- Ring producer/consumer indices are shared with emulation; compiler barriers around descriptor access are intentional and should not be removed casually.
- Context IDs are one-based array indices. A zero or out-of-range context from hardware would index invalid memory.
- Error paths call interrupt/resource shutdown helpers even when setup may be partial; those helpers must tolerate unset resources.
- Message-ring work must be flushed or disabled before reset/remove frees ring memory.
- DMA mapping paths distinguish single SG, multi-SG, and direct-buffer cases; unmap symmetry is critical.
- This snapshot contains visible source anomalies such as duplicate `return pvscsi_reg_read()`, duplicate `base = adapter->msgRingPA`, and an extra opening brace in `pvscsi_release_resources()`, which are build-review signals.

## Test/Build Signals
- Build should cover MSI-X enabled, MSI only, and INTx fallback configurations.
- Probe success logs DMA width, maximum target count, ring pages, interrupt mode, request coalescing state, adapter revision, and host number.
- Runtime validation should include normal I/O, high queue depth, multi-segment SG I/O, underrun residuals, check condition/sense handling, abort, device reset, bus reset, host reset, message-ring hotplug, shutdown, and remove.
- Failure-path validation should inject allocation failures for rings, contexts, SG pages, IRQ vectors, request IRQ, and `scsi_add_host()`.
