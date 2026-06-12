# Research: sources/linux/include/uapi/rdma/mlx5-abi.h

## Purpose
Defines Mellanox/NVIDIA mlx5 provider ABI structures for context, PD, device query, CQ/SRQ/QP/WQ/AH/flow creation, queue modification, mmap commands, clock info, RSS, packet pacing, striding RQ, tunnel offloads, and flow counters.

## Important APIs/Data Structures
- `MLX5_IB_UVERBS_ABI_VERSION` version-tags the provider ABI.
- `struct mlx5_ib_alloc_ucontext_req/resp`, `mlx5_ib_query_device_resp`, `mlx5_ib_create_cq/resp`, `mlx5_ib_create_qp/resp`, `mlx5_ib_create_wq`, `mlx5_ib_create_ah_resp`, `mlx5_ib_modify_qp/resp`, `mlx5_ib_clock_info`, and `mlx5_ib_create_flow` are key payloads.
- Enums define QP/SRQ/WQ flags, library/context caps, inline modes, flow action flags, RSS fields, packet pacing caps, MPW/SW parsing/tunnel offloads, response masks, and mmap commands.

## Control Flow
- User space allocates context with requested BlueFlame/UAR/devx capabilities, queries device features, maps required pages, then creates queues with provider buffer addresses and flags.
- Optional response fields are gated by comp masks and response masks; queue creation may include RSS, DCI streams, UAR page indexes, real-time timestamps, or striding RQ options.
- Mmap commands select regular, write-combining, non-cacheable, clock, dynamic allocation, and device-memory mappings.

## Dependencies
- Includes `<linux/types.h>`, `<linux/if_ether.h>`, `<rdma/ib_user_ioctl_verbs.h>`, and `<rdma/mlx5_user_ioctl_verbs.h>`.

## Integration Points
- Used by mlx5 rdma-core provider and kernel mlx5_ib driver for both classic uverbs provider data and newer ioctl features.
- Tightly integrates with mlx5-specific ioctl object IDs from `mlx5_user_ioctl_cmds.h` and verbs values from `mlx5_user_ioctl_verbs.h`.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- This header has many feature-gated fields; user space must check masks and `response_length` before consuming extensions.
- Mmap command values are ABI and some values intentionally preserve compatibility with old libmlx5 behavior.
- Clock-info shared memory requires careful synchronization around the kernel-updating flag.

## Test/Build Signals
- Build signal is mlx5 provider/kernel compilation against the same structures and included ioctl-verb definitions.
- Runtime signals include successful ucontext allocation, capability query, mmap of UAR/clock pages, queue creation, and feature-specific tests for RSS, packet pacing, striding RQ, and flow counters.

