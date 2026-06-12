# Research: sources/linux/include/uapi/linux/nvme_ioctl.h

## Purpose
This header defines the userspace ioctl and io_uring command ABI for sending NVMe admin and I/O commands through Linux block/NVMe device file descriptors.

## Important APIs/Data Structures
`struct nvme_user_io` describes block I/O submission fields such as opcode, control, block count, metadata pointer, data address, starting LBA, DSM, and protection information tags. `struct nvme_passthru_cmd` and `struct nvme_passthru_cmd64` expose generic command dwords, buffers, timeouts, and result fields; the 64-bit variant supports 64-bit results and vectored I/O via `vec_cnt`. `struct nvme_uring_cmd` mirrors the 64-bit command without the result field for async io_uring commands. Ioctls include identity, admin passthrough, submit I/O, I/O passthrough, reset, subsystem reset, rescan, 64-bit passthrough, vector passthrough, and io_uring command opcodes.

## Control Flow
Userspace fills a command struct and issues an ioctl against an NVMe controller or namespace fd. Admin commands use `NVME_IOCTL_ADMIN_CMD` or `NVME_IOCTL_ADMIN64_CMD`; namespace I/O can use `NVME_IOCTL_SUBMIT_IO`, `NVME_IOCTL_IO_CMD`, or 64-bit variants. Async callers use `NVME_URING_CMD_*` opcodes with io_uring command submission.

## Dependencies
The header includes `<linux/types.h>` for fixed-width fields. It relies on ioctl macros supplied through userspace Linux headers.

## Integration Points
This ABI is consumed by NVMe management tools, test tools, storage libraries, and io_uring-based applications. It integrates with NVMe controller and namespace character/block nodes and maps directly to NVMe command dword layouts.

## Risks
Pointer fields are represented as `__u64`, so compatibility and address validation matter. Misusing admin versus I/O command paths can target the wrong object. Data length and vector count share a union in `nvme_passthru_cmd64`; callers must match it to the ioctl variant. Reset and rescan ioctls have device-wide side effects.

## Test/Build Signals
Build tests can check struct offsets and ioctl macro availability. Runtime tests usually use harmless commands such as identify, feature get, or read-only namespace queries, and should validate result propagation, timeout handling, vector command behavior, and rejection of invalid buffer lengths.
