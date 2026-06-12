# Research: sources/linux/drivers/scsi/mpt3sas/mpi/mpi2_pci.h

## Purpose

`mpi2_pci.h` defines MPI v2.6 PCIe-attached-device constants and the NVMe encapsulated command request/reply formats used by tri-mode controllers. It provides the on-wire ABI for identifying PCIe device classes and for submitting an NVMe command through the Fusion-MPT MPI transport rather than directly through an NVMe PCI queue.

## Important APIs/Data Structures

- PCIe `DeviceInfo` bit definitions classify devices as direct-attached, no device, PCI switch, NVMe, or SCSI.
- `MPI26_NVME_ENCAPSULATED_REQUEST` carries a target `DevHandle`, command length, optional error-response buffer address and length, transfer `DataLength`, direction/queue/address-space `Flags`, and the beginning of the embedded NVMe command at `NVMe_Command[4]`.
- `MPI26_NVME_ENCAPSULATED_ERROR_REPLY` returns the target handle, command length, standard `IOCStatus`/`IOCLogInfo`, and `ErrorResponseCount`.
- NVMe flags distinguish admin versus I/O submission queues, system versus ioctl error response address space, data direction, and forced admin error response behavior.

## Control Flow

This header has no executable control flow. It describes a request/reply exchange: host code builds `MPI26_NVME_ENCAPSULATED_REQUEST`, points the data and error-response fields at host-managed buffers when needed, sends it through the controller's MPI request path, then interprets `MPI26_NVME_ENCAPSULATED_ERROR_REPLY` and any returned error response data.

## Dependencies

The structures use the MPI scalar aliases `U8`, `U16`, `U32`, and `U64`, so they depend on the common MPI type definitions from `mpi2_type.h` or an equivalent included earlier. They also depend on higher-level MPI function codes and SGL handling that are not defined in this file. Device handles and IOC status values are shared with the broader controller protocol.

## Integration Points

The PCIe device info values are referenced by PCIe device-status events and PCIe configuration pages. The NVMe encapsulated message integrates with controller discovery data from IOC facts and PCIe topology events in `mpi2_ioc.h`, because callers need a valid `DevHandle` and protocol capability before sending an encapsulated NVMe command. The error-response address-space flags connect the request to either system memory or an ioctl-owned buffer path.

## Risks

- The embedded `NVMe_Command[4]` is only the first visible bytes of a variable command payload; callers must size and copy the complete request according to `EncapsulatedCommandLength`.
- Incorrect data-direction flags can cause DMA mapping mistakes or firmware rejection.
- `ErrorResponseBaseAddress` and allocation length must match the selected address space, otherwise error reporting can fail or write into the wrong buffer.
- The file is v2.6-specific. Using `MPI26_` message definitions on older MPI v2.0/v2.5 products would be incompatible.

## Test/Build Signals

Build validation should confirm the header compiles with the rest of the MPI set and that any user of the NVMe encapsulation message has the required function-code definitions in scope. Runtime signals include successful NVMe passthrough commands, correct IOC status decoding, valid returned error-response counts, and correct PCIe device classification during topology/status event handling.
