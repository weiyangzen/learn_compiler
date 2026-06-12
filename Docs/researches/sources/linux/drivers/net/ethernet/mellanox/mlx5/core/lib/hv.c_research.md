# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/hv.c

## Purpose
Provides thin mlx5 wrappers around Hyper-V PCI configuration block access and invalidation callback registration.

## Important APIs/Data Structures
Public APIs are `mlx5_hv_read_config()`, `mlx5_hv_write_config()`, `mlx5_hv_register_invalidate()`, and `mlx5_hv_unregister_invalidate()`. The shared helper `mlx5_hv_config_common()` validates block alignment and dispatches reads or writes.

## Control Flow
Read/write calls require `offset` aligned to `HV_CONFIG_BLOCK_SIZE_MAX` and `len` exactly equal to that block size. The helper computes a block ID, calls Hyper-V read or write, verifies full read length, logs errors, and returns status. Invalidation registration passes the device PCI handle, context, and callback to Hyper-V; unregister clears both callback and context.

## Dependencies
Depends on `CONFIG_PCI_HYPERV_INTERFACE`, Linux Hyper-V PCI APIs, mlx5 core logging, and `dev->pdev`.

## Integration Points
Used by `hv_vhca.c` to exchange control and data blocks with the Hyper-V host and to receive block invalidation notifications.

## Risks
Only full fixed-size blocks are supported; partial accesses return `-EINVAL`. Read success requires Hyper-V to report the full block length. Error logs include len and offset but not block ID. Callers must ensure buffers are block-sized.

## Test/Build Signals
Build only when Hyper-V PCI interface support is enabled. Runtime tests should cover aligned read/write, unaligned or short access rejection, short read mapped to `-EIO`, and callback registration/unregistration.
