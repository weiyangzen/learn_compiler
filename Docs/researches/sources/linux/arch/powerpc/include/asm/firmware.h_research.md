# Research: sources/linux/arch/powerpc/include/asm/firmware.h

## Purpose
Defines the firmware feature-bit namespace and runtime predicate used to describe PowerPC platform firmware capabilities.

## Important APIs/data structures
The file enumerates many `FW_FEATURE_*` bits, build-dependent aggregate enums such as `FW_FEATURE_PSERIES_POSSIBLE`, `FW_FEATURE_POWERNV_POSSIBLE`, `FW_FEATURE_POSSIBLE`, and `FW_FEATURE_ALWAYS`, the global `powerpc_firmware_features`, the predicate `firmware_has_feature()`, FWNMI hooks `system_reset_fwnmi()` and `machine_check_fwnmi()`, FWNMI state variables, firmware fixup section bounds, and `pseries_probe_fw_features()`.

## Control flow
Platform setup populates `powerpc_firmware_features`, and runtime code queries `firmware_has_feature()` which first short-circuits always-on features and then intersects build-possible features with the runtime bitmask. pSeries feature probing may populate those bits during boot.

## Dependencies
Depends on `asm/asm-const.h` and many config symbols that decide which platform families contribute possible or always-on firmware features.

## Integration points
Used across PowerPC arch code for SPLPAR, OPAL, PS3, hash-MMU, dynamic memory, watchdog, ultravisor, and many other firmware-mediated behaviors.

## Risks
The distinction between possible and always features is subtle but important. Wrong aggregation would either hide supported functionality or allow code to assume firmware services that do not exist.

## Test/build signals
Build signals are broad inclusion across firmware-aware subsystems. Runtime confidence comes from correct feature probing and behavior on pSeries, PowerNV, PS3, and native systems.
