# Research: sources/linux/include/uapi/rdma/mlx4-abi.h

## Purpose
Defines Mellanox mlx4 provider ABI structures for legacy and current ucontext allocation, PD/CQ/SRQ/QP/WQ creation, RSS support, and extended query-device capabilities.

## Important APIs/Data Structures
- `MLX4_IB_UVERBS_NO_DEV_CAPS_ABI_VERSION` and `MLX4_IB_UVERBS_ABI_VERSION` capture compatibility levels.
- `struct mlx4_ib_alloc_ucontext_resp_v3`, `mlx4_ib_alloc_ucontext_resp`, `mlx4_ib_alloc_pd_resp`, `mlx4_ib_create_cq/resp`, `mlx4_ib_resize_cq`, `mlx4_ib_create_srq/resp`, `mlx4_ib_create_qp_rss`, `mlx4_ib_create_qp`, `mlx4_ib_create_wq`, `mlx4_ib_modify_wq`, and `mlx4_uverbs_ex_query_device_resp` are central.
- RSS hash function/field enums and TSO/RSS capability structures expose packet steering/offload behavior.

## Control Flow
- User space allocates context, then creates queues and optionally configures RSS or WQ objects using provider payloads.
- Extended query-device returns TSO and RSS capability masks so user space can decide whether to create raw-packet/RSS resources.

## Dependencies
- Includes `<linux/types.h>` and is used with core uverbs commands.

## Integration Points
- Used by mlx4 rdma-core provider and Mellanox ConnectX-3-era kernel driver code.
- RSS and TSO extensions connect generic verbs resources to Ethernet/RoCE packet steering.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- The v3 response structure preserves old userspace behavior; removing it would break compatibility with older providers.
- Hash field combinations must follow documented constraints, especially mutually exclusive IPv4/IPv6 and TCP/UDP selections.

## Test/Build Signals
- Build signal is provider compilation against the expected mlx4 ABI version.
- Runtime signals include context/CQ/QP creation and correct RSS/TSO capability reporting on supported hardware.

