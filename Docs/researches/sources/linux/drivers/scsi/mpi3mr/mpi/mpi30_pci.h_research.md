# Research: sources/linux/drivers/scsi/mpi3mr/mpi/mpi30_pci.h

## Purpose
Provides the small MPI 3.0 PCIe/NVMe flag subset used by mpi3mr for NVMe encapsulated commands. It defines the maximum number of encapsulated commands when not already provided and the bit fields that choose admin versus I/O submission queue behavior and forced admin error-reply behavior.

## Important APIs/Data Structures
The file contains constants only. `MPI3_NVME_ENCAP_CMD_MAX` defaults to `1`. `MPI3_NVME_FLAGS_FORCE_ADMIN_ERR_REPLY_MASK`, shift, and values describe whether forced admin error replies are disabled except on failure or enabled for all cases. `MPI3_NVME_FLAGS_SUBMISSIONQ_MASK`, shift, and values select `MPI3_NVME_FLAGS_SUBMISSIONQ_IO` or `MPI3_NVME_FLAGS_SUBMISSIONQ_ADMIN`.

## Control Flow
There is no executable control flow. Callers construct an NVMe encapsulated request elsewhere and OR these flag values into the request flag field according to the target NVMe command path.

## Dependencies
The header depends only on preprocessor definitions and include guards. In normal driver use it is pulled in by `mpi3mr.h` alongside transport, IOC, SAS, config, init, image, and tool protocol headers.

## Integration Points
`mpi3mr.h` includes this file so BSG, SCSI, and firmware paths can build NVMe encapsulated MPI requests consistently. `mpi3mr_app.c` handles NVMe encapsulated BSG commands and builds PRP or SGL data pointers; this header supplies the related transport flag vocabulary for those request frames.

## Risks
Because these are wire-protocol bit definitions, incorrect values would route NVMe commands to the wrong submission queue or alter error-reply expectations. The conditional definition of `MPI3_NVME_ENCAP_CMD_MAX` means another included header can override it; build order should remain intentional.

## Test/Build Signals
Compile mpi3mr with NVMe encapsulated command support and exercise BSG NVMe passthrough for both admin and I/O style requests. Useful runtime signals are correct completion behavior for admin commands, expected error reply availability when force-admin-error-reply flags are set, and absence of regressions in PRP/SGL construction paths.
