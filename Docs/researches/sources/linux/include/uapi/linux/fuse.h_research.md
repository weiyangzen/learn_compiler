# Research: sources/linux/include/uapi/linux/fuse.h

## Purpose
This header defines the FUSE and CUSE kernel-userspace protocol ABI. It covers version negotiation, request/response headers, filesystem operation opcodes, capability flags, request payload structs, notification payloads, device ioctls, passthrough/backing maps, DAX mappings, security-context extensions, supplementary groups, and io_uring support.

## Important APIs/Data Structures
Core version constants are `FUSE_KERNEL_VERSION` 7 and minor 45. Key structs include `fuse_attr`, `fuse_statx`, `fuse_kstatfs`, `fuse_file_lock`, `fuse_in_header`, `fuse_out_header`, `fuse_entry_out`, operation payloads such as open/read/write/setattr/ioctl/poll/fallocate/lseek/copy-file-range, notification structs, `fuse_backing_map`, DAX mapping structs, extension headers, `fuse_supp_groups`, and io_uring command/header structs. Important enums are `fuse_opcode`, `fuse_notify_code`, `fuse_ext_type`, and `fuse_uring_cmd`.

## Control Flow
The kernel writes requests to `/dev/fuse`; the userspace daemon reads `fuse_in_header` plus opcode-specific payload, performs the operation, and writes `fuse_out_header` plus reply data. `FUSE_INIT` negotiates protocol minor version and capabilities. Notifications flow from userspace to kernel via special notify records, while device ioctls manage clone/backing/sync-init behavior.

## Dependencies
Outside the kernel it includes `<stdint.h>`; inside the kernel it includes `linux/types.h`. It also relies on standard layout macros such as `offsetof` and page-size context for some macros.

## Integration Points
It integrates with VFS operations, `/dev/fuse`, CUSE character devices, page cache/writeback, locking, xattrs, readdirplus, passthrough IO, DAX, idmapped mounts, security labels, and io_uring transport.

## Risks
This is a dense binary protocol with many versioned compatibility sizes. Daemons must negotiate capabilities, honor 64-bit alignment, validate variable-length names/extensions, and handle resend/timeout/io_uring semantics correctly. Opcode or struct layout changes are ABI-sensitive.

## Test/Build Signals
Signals include FUSE selftests, libfuse builds, protocol minor-version compatibility tests, filesystem operation integration tests, notification tests, passthrough/DAX/io_uring tests, and 32-bit daemon on 64-bit kernel coverage.
