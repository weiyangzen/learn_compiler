# Research: sources/linux/drivers/scsi/mpi3mr/mpi/mpi30_init.h

## Purpose
This header defines MPI 3.0 initiator-side SCSI I/O request and reply message formats plus SCSI task management constants. It is the wire-format contract used by the MPI3MR driver when submitting SCSI commands to controller firmware and decoding completions.

## Important APIs/data structures
`struct mpi3_scsi_io_cdb_eedp32` represents an extended CDB format with a 20-byte CDB, protection-information reference/application tags, tag mask, and transfer length. `union mpi3_scsi_io_cdb_union` lets the request carry a 32-byte CDB, the EEDP32 format, or an SGE common structure for separate CDB storage.

`struct mpi3_scsi_io_request` is the primary initiator request. It carries host tag, function, change count, device handle, flags, skip count, data length, LUN, CDB union, and four SGL unions. Flag macros encode large-CDB handling, task attributes, command priority, data direction, DMA/protection operation, and firmware-divert reasons. `MPI3_SCSIIO_METASGL_INDEX` identifies the metadata SGL slot.

`struct mpi3_scsi_io_reply` is the completion format. It includes host tag, IOC status/log info, SCSI status, SCSI state, device handle, transfer and sense counts, response data, task tag, status qualifier, EEDP observed values and error offset, and sense data buffer address. The header also defines SCSI status values, sense-state bits, response-data field masks, unknown task tag value, task management message flag, task management task types, and task management response codes.

## Control flow
There is no executable control flow in the header. The intended driver flow is to translate a Linux `scsi_cmnd` into `mpi3_scsi_io_request`, set data direction and task attribute flags, encode the target LUN and CDB, attach data and optional metadata SGLs, then submit the request to firmware. On completion, driver code decodes `mpi3_scsi_io_reply`, maps IOC/SCSI status and state to Linux command results, handles residuals through `transfer_count`, and consumes sense data when the sense state reports valid sense.

Task-management flows use the task type and response code constants when aborting tasks, resetting targets or LUNs, clearing task sets, querying task state, or issuing I_T nexus reset.

## Dependencies
The header depends on Linux endian typedefs, including both little-endian fields and the big-endian protection `primary_reference_tag`. It also depends on MPI common SGL definitions: `struct mpi3_sge_common` and `union mpi3_sge_union`. The structures are intended to be used by driver code that owns request tagging, queue submission, DMA mapping, sense-buffer allocation, and conversion between Linux SCSI result semantics and MPI reply fields.

## Integration points
These definitions sit between the SCSI midlayer command path and MPI3 controller firmware. Device handles come from configuration/device discovery, request host tags tie completions back to driver commands, SGLs integrate with the driver's DMA mapping layer, and reply SCSI status/state fields integrate with completion, autosense, residual, and error handling. Task-management constants integrate with SCSI error recovery paths.

## Risks
Request flags contain several overlapping masks, so incorrect shifts or combinations can produce the wrong data direction, task attribute, CDB format, or protection operation. The CDB union requires agreement between large-CDB flags and where the CDB bytes or SGE live. Sense validity is split between SCSI status, state bits, sense count, and sense buffer address, so completion code must not assume sense data exists solely from check condition. Protection-information fields mix big-endian and little-endian types and require careful conversion.

The fixed four-entry SGL array reserves an index for metadata; callers must not overwrite metadata or data SGL placement. Task-management response codes distinguish completion, success, failure, unsupported, invalid LUN, overlapped tag, queued-on-IOC, and NVMe denial, so collapsing them too aggressively can weaken recovery diagnostics.

## Test/build signals
Build signals are successful compilation of MPI3MR request construction and reply decoding code with the common MPI SGL definitions. Functional tests should cover no-data, read, write, protection metadata, CDBs longer than 16 bytes, separate CDB buffers, check-condition with valid sense, busy/task-set-full statuses, residual transfer counts, EEDP observed-value validity flags, and each supported task-management type. Runtime signals include correct SCSI command completion, autosense handling, and error-recovery behavior under abort and reset paths.
