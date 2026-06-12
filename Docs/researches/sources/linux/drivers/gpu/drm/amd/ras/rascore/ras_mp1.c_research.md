# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_mp1.c

## Purpose
`ras_mp1.c` is the generic MP1 RAS adapter. It selects version-specific MP1 operations and exposes helpers for querying valid MCA bank counts and dumping valid bank registers.

## Important APIs/Data Structures
Public APIs are `ras_mp1_hw_init/fini`, `ras_mp1_get_bank_count`, and `ras_mp1_dump_bank`. It fills `struct ras_mp1` with `mp1_ip_version`, platform `sys_func`, and selected `ip_func`. Supported versions are MP1 13.0.6, 13.0.14, and 13.0.12, mapped to `mp1_ras_func_v13_0`.

## Control Flow
Hardware init copies the configured IP version and MP1 system callbacks, rejects missing callbacks, selects a versioned ops table, and returns success or `-EINVAL`. Query/dump helpers dispatch through the selected ops table. Hardware fini is a no-op.

## Dependencies
It depends on `ras.h`, `ras_mp1.h`, and `ras_mp1_v13_0.h`.

## Integration Points
`ras_core_hw_init()` initializes MP1 before NBIO/UMC/GFX. ACA and firmware EEPROM code use MP1 callbacks to query banks and send EEPROM-related SMU messages.

## Risks
The helper functions assume `ip_func` is initialized. Unsupported MP1 versions block full RAS hardware init. Missing `mp1_sys_fn` is fatal because versioned implementations depend on system firmware messaging.

## Test/Build Signals
Tests should cover missing system callbacks, unsupported IP versions, and dispatch to v13 bank query/dump operations. Build should verify `mp1_ras_func_v13_0` linkage.
