# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_gfx.c

## Purpose
`ras_gfx.c` is the generic GFX RAS adapter. It selects a version-specific GFX RAS ops table based on configured IP version and exposes a single helper for translating driver GFX subblock ids into RAS TA subblock ids.

## Important APIs/Data Structures
The public APIs are `ras_gfx_hw_init()`, `ras_gfx_hw_fini()`, and `ras_gfx_get_ta_subblock()`. It stores `gfx_ip_version` and `ip_func` in `struct ras_gfx`. Supported versions in this file are `IP_VERSION(9,4,3)`, `IP_VERSION(9,4,4)`, and `IP_VERSION(9,5,0)`, all mapped to `gfx_ras_func_v9_0`.

## Control Flow
Hardware init copies `config->gfx_ip_version`, selects an ops table, and returns `RAS_CORE_OK` or `-EINVAL`. `ras_gfx_get_ta_subblock()` calls the selected table's `get_ta_subblock` method. Hardware fini is a no-op.

## Dependencies
It depends on `ras.h`, `ras_gfx_v9_0.h`, `ras_gfx.h`, and `ras_core_status.h`.

## Integration Points
`ras_core_hw_init()` initializes GFX after UMC and before EEPROM. `ras_psp.c` calls `ras_gfx_get_ta_subblock()` when preparing RAS TA GFX error injection.

## Risks
`ras_gfx_get_ta_subblock()` assumes `gfx->ip_func` is valid. Calling it before successful hw init would dereference NULL. Unsupported GFX versions fail core hardware init.

## Test/Build Signals
Tests should cover supported and unsupported IP versions and GFX TA injection paths. Build should verify `gfx_ras_func_v9_0` is linked from `ras_gfx_v9_0.c`.
