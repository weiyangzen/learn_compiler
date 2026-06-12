# Research: sources/linux/include/uapi/rdma/mana-abi.h

## Purpose
Defines Microsoft MANA RDMA provider ABI structures for CQ, QP, RC QP, work queue, and RSS queue creation.

## Important APIs/Data Structures
- `MANA_IB_UVERBS_ABI_VERSION` version-tags the ABI.
- `enum mana_ib_create_cq_flags` and `mana_ib_rx_hash_function_flags` expose creation and RSS options.
- `struct mana_ib_create_cq/resp`, `mana_ib_create_qp/resp`, `mana_ib_create_rc_qp/resp`, `mana_ib_create_wq`, `mana_ib_create_qp_rss`, `rss_resp_entry`, and `mana_ib_create_qp_rss_resp` carry queue and RSS data.

## Control Flow
- CQ and QP creation pass queue buffer information and return IDs/mmap data required for user-mode datapaths.
- RSS QP creation supplies hash configuration and returns per-entry indirection response information.

## Dependencies
- Includes `<linux/types.h>` and `<rdma/ib_user_ioctl_verbs.h>` for shared uverbs types.

## Integration Points
- Used by the MANA RDMA provider and kernel driver, especially in virtualized/cloud networking environments.
- RSS structures bridge RDMA queue creation with network steering behavior.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- RSS response arrays and hash flags require careful bounds checking and feature negotiation.
- Virtual device ABI mismatches can be hard to distinguish from host capability limitations.

## Test/Build Signals
- Build signal is provider/kernel compilation with `MANA_IB_UVERBS_ABI_VERSION`.
- Runtime signals are successful queue creation and expected RSS indirection behavior under receive traffic.

