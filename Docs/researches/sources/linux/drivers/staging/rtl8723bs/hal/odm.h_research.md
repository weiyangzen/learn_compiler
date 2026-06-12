# Research: sources/linux/drivers/staging/rtl8723bs/hal/odm.h

## Purpose
Defines the shared ODM interface, state container, constants, enums, and prototypes used by the RTL8723BS dynamic management subsystem.

## Important APIs/Data Structures
The central type is `struct dm_odm_t`, which aggregates adapter linkage, support abilities, common-info pointers, BT coexistence state, RSSI/adaptivity counters, station pointers, false-alarm data, DIG/EDCA/CFO/power-save structures, and RF calibration state. Other important types include `struct odm_phy_info`, `struct odm_packet_info`, `struct odm_rate_adaptive`, `struct odm_rf_cal_t`, `struct swat_t`, `struct fat_t`, and enums for common info, support abilities, interface, IC type, bandwidth, RF content, and config types.

## Control Flow
This header has no executable flow. It defines the contracts used by `odm.c` and component files: init/update functions populate fields, watchdog code reads live hooks, and packet PHY parsing updates per-station RSSI fields.

## Dependencies
Includes component headers for EDCA, DIG, BB power saving, dynamic TX power, and CFO tracking. It assumes driver types from `odm_types.h`/precompiled include flow and constants such as `MAX_RF_PATH`.

## Integration Points
Consumed by `rtl8723b_dm.c`, `odm.c`, `odm_HWConfig.c`, and all listed `odm_*` modules. It is the common ABI between adapter-level HAL code and ODM mechanisms.

## Risks
The large mutable struct is pointer-heavy; incorrect hook ordering or stale pointers can affect many mechanisms. Some declarations appear broader than this subset implements, so build integration depends on other HAL files.

## Test/Build Signals
Compile success validates enum/prototype consistency. Runtime validation should focus on common-info hooks, station pointer array updates, and mechanism-specific fields being initialized before watchdog use.
