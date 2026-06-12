# Research: sources/linux/include/uapi/linux/if_xdp.h

## Purpose
Defines the AF_XDP socket ABI: socket flags, ring mmap offsets, UMEM registration, statistics/options, descriptors, and TX metadata.

## Important APIs/Data Structures
This UAPI header exposes include guard `_UAPI_LINUX_IF_XDP_H`, 30 object-like macros, 0 function-like macros, 8 named struct/union declarations, 0 enum declarations. Named structures/unions: `sockaddr_xdp`, `xdp_ring_offset`, `xdp_mmap_offsets`, `xdp_umem_reg`, `xdp_statistics`, `xdp_options`, `xsk_tx_metadata`, `xdp_desc`. Enum namespaces: none. Function-like helper macros: none. Dominant constant families: `XDP_UMEM` (8), `XDP_TXMD` (3), `XDP_USE` (2), `XDP_TX` (2), `XDP_OPTIONS` (2), `XDP_PGOFF` (2), `XSK_UNALIGNED` (2), `XDP_SHARED` (1).

Representative constants and aliases:
- `XDP_SHARED_UMEM` = `(1 << 0)`
- `XDP_COPY` = `(1 << 1)`
- `XDP_ZEROCOPY` = `(1 << 2)`
- `XDP_USE_NEED_WAKEUP` = `(1 << 3)`
- `XDP_USE_SG` = `(1 << 4)`
- `XDP_UMEM_TX_METADATA_LEN` = `(1 << 2)`
- `XDP_STATISTICS` = `7`
- `XDP_UMEM_PGOFF_COMPLETION_RING` = `0x180000000ULL`
- `XDP_TXMD_FLAGS_TIMESTAMP` = `(1 << 0)`
- `XDP_TXMD_FLAGS_CHECKSUM` = `(1 << 1)`
- `XDP_TXMD_FLAGS_LAUNCH_TIME` = `(1 << 2)`
- `XDP_PKT_CONTD` = `(1 << 0)`
- `XDP_TX_METADATA` = `(1 << 1)`
- `XDP_UMEM_UNALIGNED_CHUNK_FLAG` = `(1 << 0)`

## Control Flow
Applications create an XDP socket, register UMEM, configure fill/completion/RX/TX rings, mmap offsets, then exchange xdp_desc entries and optional TX metadata with the kernel.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: `<linux/types.h>`. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
libxdp, AF_XDP applications, NIC XDP drivers, zero-copy paths, and BPF/XDP datapath code share these layouts.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
Ring offsets, unaligned UMEM address encoding, need-wakeup semantics, scatter-gather continuation, and metadata size/flags must match the kernel exactly.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
AF_XDP selftests, libxdp builds, zero-copy/copy-mode coverage, and mmap offset validation are important signals. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
