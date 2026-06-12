# Research: sources/linux/drivers/scsi/mpt3sas/mpi/mpi2_init.h

## Purpose
`mpi2_init.h` defines MPI SCSI initiator-mode message layouts for mpt3sas controllers. It covers SCSI IO requests and replies, MPI 2.5/2.6 SCSI IO variants, task management requests and replies, and SCSI Enclosure Processor status messages.

Like the sibling MPI headers, this file is a firmware ABI contract. It supplies packed request/reply field layouts, SCSI status values, task-management codes, SGL/CDB controls, EEDP protection flags, and enclosure slot-status bits.

## Important APIs/Data Structures
- `MPI2_SCSI_IO_CDB_EEDP32` combines a 20-byte CDB with T10 protection reference/application tags and transfer length.
- `MPI2_SCSI_IO_CDB_UNION` allows the CDB area to be interpreted as a 32-byte CDB, EEDP CDB format, or simple MPI SGE.
- `MPI2_SCSI_IO_REQUEST` is the MPI 2.0 SCSI IO request. It includes target `DevHandle`, sense buffer address/length, SGL flags and offsets, data lengths, IO flags, EEDP fields, LUN, SCSI control word, CDB union, optional vendor region, and first SGL.
- `MPI25_SCSI_IO_CDB_UNION` and `MPI25_SCSI_IO_REQUEST` are MPI 2.5/2.6 variants. They replace some SGL flag layout with `DMAFlags`, use IEEE 64-bit SGE in the CDB union, and expose fast-path, escape passthrough, and port request IO flags.
- `MPI2_SCSI_IO_REPLY` reports command completion: SCSI status/state, IOC status/log info, transfer and sense counts, response info, task tag, status qualifier, bidirectional count, and MPI 2.5+ EEDP observed/error fields.
- `MPI2_SCSI_TASK_MANAGE_REQUEST` and `MPI2_SCSI_TASK_MANAGE_REPLY` define abort, reset, query, clear ACA, and related task-management exchanges.
- `MPI2_SEP_REQUEST` and `MPI2_SEP_REPLY` define enclosure processor read/write status commands by device handle or enclosure/slot address.
- Macro groups define message flags for sense address spaces, SGL formats, CDB address space, large CDB and bidirectional IO, EEDP operations, data direction, task priority, task attributes, TLR control, DMA protection layouts, SCSI status codes, SCSI state bits, response-info masks, task-management response codes, and enclosure slot-status flags.

## Control Flow
The expected initiator flow is encoded by the message pairs:

1. Build an `MPI2_SCSI_IO_REQUEST` or `MPI25_SCSI_IO_REQUEST` for a target `DevHandle`, LUN, CDB, direction, data length, sense buffer, and SGL.
2. Set `Control` data-direction, task attribute, task/command priority, and TLR bits; set `IoFlags` for CDB length, large CDB, bidirectional IO, fast path, or MPI 2.6 passthrough behavior as appropriate.
3. If end-to-end data protection is active, populate EEDP flags, block size, reference tags, application tags, and compatible/escape mode fields.
4. Firmware completes the request with `MPI2_SCSI_IO_REPLY`; host code checks `IOCStatus`, `SCSIStatus`, `SCSIState`, sense counts, transfer counts, and optional EEDP observed values.
5. Error recovery builds `MPI2_SCSI_TASK_MANAGE_REQUEST` with a `TaskType`, optional `TaskMID`, and reset-related message flags; completion is decoded through task-management response codes and response-info masks.
6. Enclosure LED or slot state operations use `MPI2_SEP_REQUEST` with action, addressing mode, and `SlotStatus`, then consume `MPI2_SEP_REPLY`.

## Dependencies
- Uses MPI scalar aliases `U8`, `U16`, `U32`, and Linux `__be32` for big-endian primary EEDP reference tag representation.
- Uses SGE types from other MPI headers: `MPI2_SGE_SIMPLE_UNION`, `MPI2_SGE_IO_UNION`, `MPI2_IEEE_SGE_SIMPLE64`, and `MPI25_SGE_IO_UNION`.
- LUN field decoding is delegated to common `MPI2_LUN_*` definitions in `mpi2.h`.
- Request `Function` values, IOC status values, and common message framing are defined outside this header.

## Integration Points
- SCSI command submission code maps block/SCSI midlayer commands into `MPI2_SCSI_IO_REQUEST` or `MPI25_SCSI_IO_REQUEST`.
- Completion handling decodes `MPI2_SCSI_IO_REPLY` into SCSI result, sense handling, transfer residue, and protection-information error reporting.
- Error-handling paths use task-management requests for aborts, logical-unit resets, target resets, and PCIe/SAS reset styles.
- Enclosure management paths use SEP messages to read or set slot state such as identify, remove-ready/request-remove, rebuild, hot spare, faulty, predicted fault, and power-off status.
- DMA mapping and scatter-gather setup integrate through the SGL offset fields, SGL format flags, and the final SGL union in each IO request.

## Risks
- MPI 2.0 and MPI 2.5/2.6 requests are similar but not identical. Mixing `SGLFlags` and `DMAFlags`, SGE union types, or IO flag meanings can generate malformed IO frames.
- `Control` and `IoFlags` duplicate some concepts, such as bidirectional IO and data direction; inconsistent combinations can produce firmware errors or incorrect data movement.
- EEDP fields include endian-sensitive tags and multiple operation modes. Incorrect flags can cause false protection failures or missed guard/application/reference tag errors.
- Optional vendor-unique regions are controlled by preprocessor symbols and change request layout if enabled.
- Task-management reset flags are protocol-specific; PCIe and SAS reset values share fields but do not have the same semantics.
- Sense buffer address-space flags and SGL address-space flags must match where buffers actually reside.

## Test/Build Signals
- Header-level signal: a translation unit including this file with the MPI SGE and scalar type definitions should compile cleanly.
- IO construction signal: generated SCSI IO frames should have the documented offsets for CDB at 0x40 and first SGL at 0x60 in both MPI 2.0 and MPI 2.5/2.6 request layouts.
- Completion signal: tests or traces should verify decoding of good status, check condition with autosense, busy/task-set-full, transport termination, and EEDP observed-value flags.
- Error-recovery signal: task-management requests should produce expected response codes for supported abort/reset/query operations and should preserve `TaskMID` handling for abort-task flows.
