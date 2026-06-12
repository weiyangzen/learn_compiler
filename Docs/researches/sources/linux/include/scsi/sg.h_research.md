# Research: sources/linux/include/scsi/sg.h

## Purpose
`sg.h` defines the SCSI generic userspace ABI for SG v3 and older SG interfaces. It exposes SG_IO request/response structures, transfer directions, flags, status encodings, ioctl numbers, request-table structures, reset controls, defaults, and compatibility layouts.

## Important APIs/Data Structures
- `sg_iovec_t` describes user scatter-gather elements.
- `sg_io_hdr_t` is the main SG v3 command header containing interface ID, transfer direction, CDB pointer, data/sense pointers, timeout, flags, pack ID, output status, residual, duration, and info bits.
- `struct compat_sg_io_hdr` mirrors the ABI for 32-bit compatibility under kernel builds.
- Direction constants include `SG_DXFER_NONE`, `TO_DEV`, `FROM_DEV`, `TO_FROM_DEV`, and `UNKNOWN`.
- Flags include direct I/O, mmap I/O, queue ordering, LUN inhibit, and no-transfer debug behavior.
- Status/info macros define SG result interpretation and legacy shifted SCSI status values.
- `sg_scsi_id_t`, `sg_req_info_t`, and `struct sg_header` support identity, request table, and old SG interfaces.
- Ioctls include reserved size, SCSI ID, force pack ID, queue count, table size, version, reset, `SG_IO`, request table, orphan handling, access count, timeout, command queue, debug, and next command length.

## Control Flow
Userspace submits an `sg_io_hdr_t` through `SG_IO` or write/read style SG operation. The driver copies the CDB, maps data directly or indirectly depending on flags, submits the SCSI command, fills status/sense/residual/duration/info fields, and returns completion. Older interfaces use `sg_header` and separate write/read semantics.

## Dependencies
The public ABI depends only on compiler annotations. Kernel-only compatibility support includes Linux compat types.

## Integration Points
This header is the userspace-facing passthrough interface into the SCSI midlayer and is consumed by tools such as sg utilities, diagnostics, firmware utilities, and generic device access layers. `scsi_ioctl.h` converts SG_IO headers for ioctl processing.

## Risks
This is ABI-stable: layout, constants, and semantics cannot be changed casually. User pointers require strict copy and validation. Direct/mmap I/O flags affect memory mapping and DMA behavior. Reset ioctls can disrupt active I/O, and orphan handling affects interrupted SG_IO ownership.

## Test/Build Signals
Build signals include userspace and kernel inclusion, plus 32-bit compatibility builds. Runtime signals include SG_IO passthrough, sense/status reporting, direct and indirect I/O paths, request table queries, reset ioctls, timeout behavior, and legacy `sg_header` compatibility.
