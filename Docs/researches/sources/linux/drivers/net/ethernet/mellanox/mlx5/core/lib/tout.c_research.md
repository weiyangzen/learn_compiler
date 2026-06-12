# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/tout.c

## Purpose
This file owns mlx5 timeout storage and firmware timeout discovery. It initializes software defaults, reads initialization-segment command timeouts, optionally reads the DTOR register for reset/teardown/health/reclaim timings, and exposes millisecond timeout lookup.

## Important APIs/Data Structures
Public APIs are `mlx5_tout_init`, `mlx5_tout_cleanup`, `mlx5_tout_query_iseg`, `_mlx5_tout_ms`, and `mlx5_tout_query_dtor`. `struct mlx5_timeouts` stores a `u64` millisecond value per `enum mlx5_timeouts_types`. `tout_def_sw_val` contains conservative software defaults.

## Control Flow
Initialization allocates `dev->timeouts` and fills all entries from defaults. `mlx5_tout_query_iseg` checks whether firmware timeout fields are supported, then reads command queue init and command execution values from the initialization segment and converts them to milliseconds. `mlx5_tout_query_dtor` reads the DTOR register when supported and updates the relevant timeout entries, adding related timeout components where needed.

## Dependencies
The file depends on mlx5 core device state, initialization segment MMIO fields, DTOR register access via `mlx5_core_access_reg`, mlx5 IFC access macros, integer power conversion, and the timeout enum from `tout.h`.

## Integration Points
`main.c` initializes timeouts early in `mlx5_mdev_init`, uses `mlx5_tout_ms` in firmware initialization waits, queries ISEG during function enable, and queries DTOR after startup pages are allocated. Health, reset, teardown, and page reclaim code consume these timeout values through the macro in the header.

## Risks
If firmware reports zero or unsupported fields, defaults remain in use. Conversion depends on firmware multiplier semantics: milliseconds, seconds, minutes, hours. Very large firmware values are stored in `u64`, but downstream users may convert back to jiffies or narrower units. Cleanup assumes no later timeout lookups after `dev->timeouts` is freed.

## Test/Build Signals
Tests should validate default initialization, ISEG override conversion for all multiplier units, DTOR override plus additive fields, unsupported firmware fallback, and no leaks on init failure. Build coverage should include all timeout enum users.
