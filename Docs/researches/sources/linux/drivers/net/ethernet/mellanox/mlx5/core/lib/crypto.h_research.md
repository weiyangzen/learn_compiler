# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/crypto.h

## Purpose
Defines mlx5 crypto key purpose constants and declares encryption key and DEK pool APIs for accelerator users.

## Important APIs/Data Structures
The key-purpose enum maps TLS, IPsec, MACsec, and PSP keys to firmware encryption key purposes and terminates with `MLX5_ACCEL_OBJ_TYPE_KEY_NUM`. Opaque declarations hide `struct mlx5_crypto_dek_pool`, `struct mlx5_crypto_dek`, and `struct mlx5_crypto_dek_priv`. APIs cover direct key create/destroy, pooled DEK create/destroy, object ID lookup, and global DEK private init/cleanup.

## Control Flow
No runtime control flow is present in the header. It separates direct key allocation from pooled allocation and exposes only opaque handles for pool internals.

## Dependencies
Depends on mlx5 general object key-purpose constants and `struct mlx5_core_dev` from included driver context. Users must include this after mlx5 core definitions are available.

## Integration Points
Included by TLS/IPsec/MACsec/PSP offload code that needs hardware encryption keys. Pool users call `mlx5_crypto_dek_get_id()` to bind a created key into other hardware objects.

## Risks
Opaque handles enforce lifecycle through the API, but the header does not encode which key purpose a pool owns, so callers must pair pools and consumers correctly. Direct and pooled APIs both yield object IDs, but their destroy paths differ and must not be mixed.

## Test/Build Signals
Build all crypto consumers against this header. Runtime signals come from `crypto.c`: successful key object creation, correct object IDs, pool lifecycle, and init fallback when DEK range allocation is unsupported.
