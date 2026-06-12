# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/crypto.c

## Purpose
Manages mlx5 encryption key objects for TLS, IPsec, MACsec, and PSP offloads. It supports direct one-key allocation and an optimized DEK pool mode that allocates firmware key objects in ranges, reuses offsets, and synchronizes crypto state before reuse.

## Important APIs/Data Structures
Public APIs are `mlx5_create_encryption_key()`, `mlx5_destroy_encryption_key()`, `mlx5_crypto_dek_pool_create()`, `mlx5_crypto_dek_pool_destroy()`, `mlx5_crypto_dek_create()`, `mlx5_crypto_dek_destroy()`, `mlx5_crypto_dek_get_id()`, `mlx5_crypto_dek_init()`, and `mlx5_crypto_dek_cleanup()`. `struct mlx5_crypto_dek_pool` owns bulk lists, counters, locks, sync/destroy work, and key purpose. `struct mlx5_crypto_dek_bulk` tracks a range of object IDs with `in_use` and `need_sync` bitmaps. `struct mlx5_crypto_dek` is the user-facing handle.

## Control Flow
Direct mode creates a single encryption key general object and destroys it on release. Pooled mode initializes a maximum log object range, syncs all crypto types, then pool users pop an available offset from a partial, available, or newly-created bulk. The key is programmed with MODIFY_GENERAL_OBJECT. Destroy clears the in-use bit; if enough freed keys accumulate, sync work runs `SYNC_CRYPTO`, resets `need_sync` to match current use, moves reusable bulks between full/partial/available lists, and schedules extra idle bulks for async destruction.

## Dependencies
Depends on mlx5 general object create/modify/destroy commands, `SYNC_CRYPTO`, mlx5 crypto capabilities, hardware PDN from `mdev->mlx5e_res.hw_objs.pdn`, kernel bitmap/list/mutex/spinlock/workqueue APIs, and explicit stack key zeroing via `memzero_explicit()`.

## Integration Points
Encryption offload users create DEK pools for a key purpose and allocate `struct mlx5_crypto_dek` handles. The returned object ID is programmed into other hardware contexts. Driver init stores `mlx5e_res.dek_priv` from `mlx5_crypto_dek_init()` to enable pooled allocation.

## Risks
Key reuse is correct only after firmware `SYNC_CRYPTO`; using a freed-but-unsynced offset would risk stale key material. Pool list counters and bitmaps must stay consistent across allocation, destroy, sync, and delayed bulk free. `mlx5_crypto_dek_create()` returns after pushing a failed pooled key back, so error paths must not double-free. Direct destroy ignores command errors. Key sizes are limited to 128 or 256 bits.

## Test/Build Signals
Test with devices both with and without `log_dek_max_alloc`. Cover 128-bit and 256-bit keys, invalid sizes, bulk allocation, offset reuse after sync threshold, pool destroy with pending sync/destroy work, and failure injection for create/modify/sync commands. Security checks should verify stack command buffers are zeroed after carrying key material.
