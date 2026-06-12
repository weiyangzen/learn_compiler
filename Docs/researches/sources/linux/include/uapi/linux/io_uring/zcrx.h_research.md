# Research: sources/linux/include/uapi/linux/io_uring/zcrx.h

## Purpose
Defines io_uring zero-copy receive ring entries, completion entries, mmap offsets, area/interface queue registration structures, control operations, flags, and feature bits.

## Important APIs/Data Structures
This UAPI header exposes include guard `LINUX_IO_ZCRX_H`, 2 object-like macros, 0 function-like macros, 8 named struct/union declarations, 4 enum declarations. Named structures/unions: `io_uring_zcrx_rqe`, `io_uring_zcrx_cqe`, `io_uring_zcrx_offsets`, `io_uring_zcrx_area_reg`, `io_uring_zcrx_ifq_reg`, `zcrx_ctrl_flush_rq`, `zcrx_ctrl_export`, `zcrx_ctrl`. Enum namespaces: `io_uring_zcrx_area_flags`, `zcrx_reg_flags`, `zcrx_features`, `zcrx_ctrl_op`. Function-like helper macros: none. Dominant constant families: `IORING_ZCRX` (2).

Representative constants and aliases:
- `IORING_ZCRX_AREA_SHIFT` = `48`
- `IORING_ZCRX_AREA_MASK` = `(~(((__u64)1 << IORING_ZCRX_AREA_SHIFT) - 1))`

## Control Flow
Applications register zcrx memory areas and interface queues, receive packets through request/completion rings, and issue control operations such as flush or export.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: `<linux/types.h>`. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
io_uring networking, NIC receive queues, memory registration, query.h payloads, and high-throughput packet consumers depend on these layouts.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
Area token encoding, ring offsets, queue identifiers, refill/flush ordering, and feature negotiation are all ABI-sensitive.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
zcrx selftests, io_uring networking tests, mmap offset checks, and feature-query compatibility are relevant. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
