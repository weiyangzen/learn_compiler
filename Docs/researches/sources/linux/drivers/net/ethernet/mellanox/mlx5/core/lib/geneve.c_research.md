# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/geneve.c

## Purpose
Manages a single firmware Geneve TLV option object for mlx5 eswitch offload. It reference-counts users requesting the same option class/type and rejects attempts to configure a different TLV while one is active.

## Important APIs/Data Structures
Public APIs are `mlx5_geneve_create()`, `mlx5_geneve_destroy()`, `mlx5_geneve_tlv_option_add()`, and `mlx5_geneve_tlv_option_del()`. `struct mlx5_geneve` stores the device pointer, current option class/type, firmware object ID, mutex, and refcount.

## Control Flow
Create allocates the state and initializes the mutex. Add locks the object; if an identical TLV already exists it increments refcount, if a different TLV exists it returns unsupported, otherwise it creates a `GENEVE_TLV_OPT` general object and records its ID. Delete decrements refcount and destroys the firmware object when the last user releases it. Destroy frees the state and destroys a still-referenced object during unload.

## Dependencies
Depends on Geneve option structures, mlx5 general object commands, firmware capability `GENEVE_TLV_OPT`, and mutex synchronization.

## Integration Points
Used by eswitch/tunnel offload code that needs hardware parsing of a specific Geneve TLV option. The object ID is retained internally; users interact by adding/removing references to a shared configured TLV.

## Risks
Only one TLV class/type is supported at a time. `mlx5_geneve_tlv_option_del()` decrements without checking zero first, so callers must balance add/delete. Destroy is lockless because it assumes unload quiescence. Firmware destroy errors are ignored.

## Test/Build Signals
Requires `CONFIG_MLX5_ESWITCH` for real APIs. Test add/delete balance, duplicate same-option references, rejection of different options, unsupported firmware capability, and unload with active refcount.
