# Research: sources/linux/include/uapi/linux/io_uring.h

## Purpose
Defines the main io_uring syscall ABI: submission and completion entries, setup parameters, ring offsets, operation codes, setup/submit/feature flags, registration operations, restrictions, buffer rings, wait/cancel structures, and helper result layouts.

## Important APIs/Data Structures
This UAPI header exposes include guard `LINUX_IO_URING_H`, 124 object-like macros, 0 function-like macros, 29 named struct/union declarations, 14 enum declarations. Named structures/unions: `io_uring_sqe`, `io_uring_attr_pi`, `io_uring_cqe`, `io_sqring_offsets`, `io_cqring_offsets`, `io_uring_params`, `io_uring_files_update`, `io_uring_region_desc`, `io_uring_mem_region_reg`, `io_uring_rsrc_register`, `io_uring_rsrc_update`, `io_uring_rsrc_update2`, `io_uring_probe_op`, `io_uring_probe`, `io_uring_restriction`, `io_uring_task_restriction`, `io_uring_clock_register`, `io_uring_clone_buffers`, plus 11 more. Enum namespaces: `io_uring_sqe_flags_bit`, `io_uring_op`, `io_uring_msg_ring_flags`, `io_uring_register_op`, `io_wq_type`, `<anonymous>`, `<anonymous>`, `<anonymous>`, `io_uring_register_pbuf_ring_flags`, `io_uring_napi_op`, `io_uring_napi_tracking_strategy`, `io_uring_register_restriction_op`, `<anonymous>`, `io_uring_socket_op`. Function-like helper macros: none. Dominant constant families: `IORING_SETUP` (21), `IORING_FEAT` (18), `IORING_TIMEOUT` (9), `IORING_CQE` (9), `IORING_ENTER` (8), `IOSQE` (7), `IORING_ASYNC` (6), `IORING_NOP` (6).

Representative constants and aliases:
- `IORING_RW_ATTR_FLAG_PI` = `(1U << 0)`
- `IORING_FILE_INDEX_ALLOC` = `(~0U)`
- `IOSQE_FIXED_FILE` = `(1U << IOSQE_FIXED_FILE_BIT)`
- `IOSQE_IO_DRAIN` = `(1U << IOSQE_IO_DRAIN_BIT)`
- `IOSQE_IO_LINK` = `(1U << IOSQE_IO_LINK_BIT)`
- `IORING_URING_CMD_MULTISHOT` = `(1U << 1)`
- `IORING_ACCEPT_MULTISHOT` = `(1U << 0)`
- `IORING_ENTER_SQ_WAKEUP` = `(1U << 1)`
- `IORING_REGISTER_FILES_SKIP` = `(-2)`
- `IO_URING_OP_SUPPORTED` = `(1U << 0)`
- `IORING_TIMESTAMP_HW_SHIFT` = `16`
- `IORING_TIMESTAMP_TYPE_SHIFT` = `(IORING_TIMESTAMP_HW_SHIFT + 1)`
- `IORING_CQE_F_TSTAMP_HW` = `((__u32)1 << IORING_TIMESTAMP_HW_SHIFT)`
- `IOSQE_IO_HARDLINK` = `(1U << IOSQE_IO_HARDLINK_BIT)`

## Control Flow
Applications call io_uring_setup, mmap rings using exported offsets, fill SQEs, submit operations, read CQEs, and optionally register files, buffers, personalities, restrictions, NAPI, clocks, or zero-copy receive resources.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: `<linux/fs.h>`, `<linux/types.h>`, `<linux/io_uring/zcrx.h>`, `<linux/time_types.h>`. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
liburing, filesystem/block/network io_uring implementations, io-wq, registered resource management, zcrx support, and seccomp-like restriction policies share this ABI.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
This is layout-sensitive and fast-moving UAPI: SQE/CQE size flags, union field selection by opcode, feature probing, registration opcode ranges, and 32-bit compatibility all need care.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
liburing test suites, kernel io_uring selftests, cross-arch UAPI checks, opcode probe tests, mmap offset validation, and compatibility builds are essential signals. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
