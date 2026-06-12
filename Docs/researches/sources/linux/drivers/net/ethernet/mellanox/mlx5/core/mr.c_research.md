# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/mr.c

## Purpose
This file provides mlx5 core firmware-command wrappers for memory keys, protection signature vectors, and the special terminate scatter-list memory key.

## Important APIs/Data Structures
Exported functions are `mlx5_core_create_mkey`, `mlx5_core_destroy_mkey`, `mlx5_core_query_mkey`, `mlx5_core_create_psv`, `mlx5_core_destroy_psv`, and `mlx5_core_get_terminate_scatter_list_mkey`. The helper `mlx5_get_psv` extracts one of four PSV indices from create output. The functions use mlx5 command input/output structures and convert between mkey values and firmware mkey indices.

## Control Flow
Mkey creation fills the opcode in caller-provided input, executes the command, reads the returned mkey index, combines it with the low bits already present in the input mkey entry, and returns the full mkey. Destroy and query build small command inputs from the mkey index and execute them. PSV creation validates the requested count against `MLX5_MAX_PSVS`, executes create, and copies each returned PSV index to the caller. Terminate scatter-list mkey lookup checks capability, queries special contexts, and falls back to the legacy constant on unsupported or failed query.

## Dependencies
The file depends on mlx5 command execution, mlx5 QP/mkey helper macros, `MLX5_MAX_PSVS`, firmware command layouts, endian conversion, and exported symbol support for other mlx5 modules.

## Integration Points
RDMA, Ethernet, storage, and memory-registration users call these exported core helpers to allocate/query/destroy hardware memory translation objects and signature validation resources. The terminate scatter-list mkey is used by queue-pair paths needing a special terminating key.

## Risks
`mlx5_core_create_mkey` trusts caller-provided input length and low mkey bits; callers must construct the input correctly. PSV creation only supports up to the firmware-defined maximum and returns `-EINVAL` otherwise. Special-context query failure silently falls back to the legacy terminate key, which is intentional but can hide firmware issues.

## Test/Build Signals
Tests should create/query/destroy mkeys with valid contexts, inject create/query failures, create/destroy PSV arrays from one to `MLX5_MAX_PSVS`, reject excessive PSV counts, and verify terminate scatter-list fallback and firmware-provided paths.
