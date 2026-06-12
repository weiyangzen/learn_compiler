# Research: sources/linux/drivers/scsi/mpi3mr/mpi/mpi30_sas.h

## Purpose
Defines the MPI 3.0 SAS-specific device information bits and SMP passthrough request/reply frames used by mpi3mr to classify SAS topology participants and send SMP commands through the controller.

## Important APIs/Data Structures
The device-info constants identify SSP, STP/SATA, and SMP target or initiator capability bits and the low-bit device type field, including no-device, end-device, and expander values. `struct mpi3_smp_passthrough_request` carries the common MPI header fields, topology change count, IO Unit port, destination SAS address, and request/response SGEs. `struct mpi3_smp_passthrough_reply` returns common reply fields, IOC status/log info, and the response data length.

## Control Flow
There is no local executable flow. The intended flow is that a caller prepares an SMP passthrough request with function `MPI3_FUNCTION_SMP_PASSTHROUGH`, fills the destination SAS address and request/response SGEs, posts it through the admin path, and decodes the reply status and response length.

## Dependencies
Depends on common MPI SGE definitions, especially `struct mpi3_sge_common`, and kernel endian/fixed-width types. The header is included by `mpi3mr.h`, which also includes the shared transport definitions that provide the SGE layout and function/status constants.

## Integration Points
The SAS transport portions of mpi3mr use the device-info constants to recognize end devices and expanders while mapping firmware configuration pages to Linux SAS transport objects. `mpi3mr_app.c` has a special BSG validation path for `MPI3_BSG_FUNCTION_SMP_PASSTHROUGH`, limiting data-in and data-out buffers to one IOCTL SGE and building at most the request/response SGEs expected by this structure.

## Risks
The request/reply layouts are firmware ABI, so endian annotations, reserved fields, and SGE positions must remain exact. SMP passthrough has two separate DMA buffers and length reporting; incorrect SGE flags or buffer sizes can produce firmware rejection, data truncation, or topology-management failures. Device-info bit interpretation also affects whether a device is reported as an expander, end device, or initiator.

## Test/Build Signals
Build signals are normal mpi3mr compilation plus references from SAS transport and BSG passthrough code. Runtime tests should issue SMP passthrough with valid request and response buffers, verify response length and IOC status handling, and validate SAS discovery paths that classify SSP/STP/SMP targets and expanders from the device-info field.
