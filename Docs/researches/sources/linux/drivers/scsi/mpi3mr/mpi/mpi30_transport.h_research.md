# Research: sources/linux/drivers/scsi/mpi3mr/mpi/mpi30_transport.h

## Purpose
Defines the core MPI 3.0 transport ABI: version values, memory-mapped system interface register layout, queue index registers, reply descriptors, SGE formats, request/reply common headers, function codes, IOC status codes, IOC log-info classes, fault codes, reset/shutdown bits, diagnostic register bits, and queue/coalescing register offsets.

## Important APIs/Data Structures
`struct mpi3_version_struct` and `union mpi3_version_union` describe the MPI version. `struct mpi3_sysif_registers` maps the controller system interface, including IOC information/configuration/status, admin queues, operational queue indexes, write-sequence, host diagnostic, fault, HCB, reply/sense free indexes, diagnostic read/write registers, scratchpad, and device-assigned registers.

Reply descriptor structures include default, address, success, target command buffer, and status descriptors, unified by `union mpi3_reply_descriptors_union`. SGE structures include `struct mpi3_sge_common`, bit bucket, extended EEDP, and `union mpi3_sge_union`. Common message structures are `struct mpi3_request_header` and `struct mpi3_default_reply`. Constants define SGE element types and EEDP flags, reply descriptor type/phase/status bits, function codes such as IOC facts/init, event notification/ack, config, SCSI IO, SMP passthrough, NVMe encapsulated, queue create/delete, toolbox, and diagnostic buffer operations, plus all base IOC status values.

## Control Flow
This header has no functions, but it defines the control surfaces used by the driver. Initialization and reset code reads and writes `mpi3_sysif_registers`, programs queue base addresses and producer/consumer indexes, enables IOC operation, performs host diagnostic reset sequences, and polls status/fault fields. Request paths fill `mpi3_request_header`-compatible frames with one of the `MPI3_FUNCTION_*` values, build SGEs, post queue indexes, and decode reply descriptors by phase and descriptor type before interpreting IOC status.

## Dependencies
Depends on kernel fixed-width and endian types and is the base protocol header for the other MPI headers in this subset. Higher-level files included by `mpi3mr.h` depend on its SGE, request header, default reply, function-code, and IOC status definitions.

## Integration Points
`mpi3mr.h` embeds `struct mpi3_sysif_registers __iomem *` in `struct mpi3mr_ioc`, uses SGE constants to define `MPI3MR_SGEFLAGS_SYSTEM_SIMPLE_END_OF_LIST`, and declares queue/reply/admin helper APIs around these transport structures. `mpi3mr_app.c` uses `struct mpi3_request_header`, `struct mpi3_sge_common`, `struct mpi3_status_reply_descriptor`, IOC statuses, function codes, and diagnostic buffer function codes while building BSG and diagnostic-buffer commands.

## Risks
The system-interface register map and reply/SGL layouts are hardware and firmware ABI. Incorrect offsets, bit masks, endian conversions, or phase handling would break queue setup, interrupt/reply processing, reset, or DMA. The SGE and EEDP flag fields combine element type, end-of-buffer/list, address space, and protection metadata; a wrong flag can turn a data buffer into a chain, omit end markers, or misprogram protection information.

Status constants are shared across many command families. Callers must mask `MPI3_IOCSTATUS_STATUS_MASK` and separately honor log-info availability; otherwise normal warning or error statuses can be misclassified. Diagnostic read/write and reset bits are especially risky because they can affect controller state.

## Test/Build Signals
Build signals include successful compilation of all mpi3mr files that include `mpi3mr.h`. Runtime coverage should include controller discovery, admin and operational queue setup, interrupt and polling reply processing, SCSI/NVMe/SMP/config/admin command completions, queue full handling, diagnostic buffer post/manage, reset/fault handling, and endian/sparse checks for little-endian fields.
