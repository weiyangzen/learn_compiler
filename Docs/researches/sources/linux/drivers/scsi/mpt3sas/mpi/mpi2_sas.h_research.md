# Research: sources/linux/drivers/scsi/mpt3sas/mpi/mpi2_sas.h

## Purpose

`mpi2_sas.h` defines SAS and SATA passthrough messages plus SAS IO Unit Control messages for MPI v2.5 and earlier. It is the protocol surface for issuing SMP management requests, ATA/SATA FIS commands, and controller-level SAS operations such as PHY resets, discovery, primitive transmission, mapping lookup, and NCQ toggles.

## Important APIs/Data Structures

- SAS status constants describe passthrough outcomes such as invalid frames, unsupported protocol, STP resource pressure, transfer length errors, NAKs, and initiator response timeout.
- SAS `DeviceInfo` constants classify end devices, expanders, SATA devices, target/initiator protocol roles, direct attachment, and enclosure processor presence.
- `MPI2_SMP_PASSTHROUGH_REQUEST` and `MPI2_SMP_PASSTHROUGH_REPLY` carry SMP request/response lengths, target SAS address, immediate flag, SGL information, SAS status, and response data.
- `MPI2_SATA_PT_SGE_UNION` abstracts MPI and IEEE simple/chain SGE formats, including MPI v2.5 IEEE 64-bit chains.
- `MPI2_SATA_PASSTHROUGH_REQUEST` carries a target `DevHandle`, passthrough flags, data length, a 20-byte command FIS, and SGL. Its reply returns SAS status, a 20-byte status FIS, status/control registers, and transfer count.
- `MPI2_SAS_IOUNIT_CONTROL_REQUEST` and reply define legacy SAS control operations and operation-specific fields such as PHY number, primitive flags, lookup method, slot number, lookup address, and IOC parameter value.

## Control Flow

For SMP passthrough, host code targets a SAS address, maps request/response buffers in the SGL, sends the request, and decodes `SASStatus` plus response length. For SATA passthrough, the host builds a command FIS, sets DMA/PIO/FPDMA/read/write flags, maps data via the SGL, and reads the returned status FIS and transfer count. For SAS IO Unit Control, the selected `Operation` determines which fields are meaningful; the reply returns common IOC status and log information.

## Dependencies

The header depends on MPI scalar aliases and SGE unions from the wider MPI header set. Comments reference SGL flag definitions from `mpi2.h`. IO unit control is explicitly version-scoped: it is for MPI v2.5 and earlier, with MPI v2.6 and later using the IO Unit Control messages in `mpi2_ioc.h`.

## Integration Points

The passthrough messages integrate with device discovery and topology data supplied by configuration pages and events. SAS addresses, device handles, physical ports, enclosure slots, and link-state events from `mpi2_ioc.h` inform which request targets are valid. The legacy SAS IO Unit Control operation set overlaps with the v2.6 `MPI26_IOUNIT_CONTROL_REQUEST` definitions in `mpi2_ioc.h`, so version negotiation from IOC facts is required before selecting the message format.

## Risks

- SMP and SATA passthrough depend on correct SGL type and direction; wrong SGL flags or data lengths can cause firmware errors or DMA faults.
- The SATA command FIS is fixed at 20 bytes; callers must format ATA registers exactly as firmware expects.
- Some fields are MPI-version-specific, such as `SGLFlags` being reserved on MPI v2.5 for passthrough requests.
- SAS IO Unit Control is replaced on MPI v2.6 and later; using it against newer firmware may fail or exercise the wrong function path.
- DeviceInfo flags combine type and protocol roles; consumers must apply the mask before interpreting the device type subfield.

## Test/Build Signals

Build signals should catch missing SGE definitions and MPI scalar aliases. Runtime signals include successful SMP discovery/management exchanges, correct ATA status FIS decoding after SATA passthrough, valid transfer counts, and expected IOC status returns for PHY reset, discovery, lookup, and NCQ operations. Version tests should verify that v2.6 controllers use the replacement IO Unit Control path instead of the legacy SAS message.
