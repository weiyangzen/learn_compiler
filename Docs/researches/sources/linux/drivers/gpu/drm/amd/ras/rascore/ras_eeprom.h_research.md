# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_eeprom.h

## Purpose
`ras_eeprom.h` declares the on-EEPROM RAS bad-page table contract and the public I2C EEPROM management API. It defines table versions, threshold modes, record address/NPS packing helpers, persistent metadata structures, and `eeprom_umc_record`, the shared bad-page record used by EEPROM and UMC code.

## Important APIs/Data Structures
Important definitions include `RAS_TABLE_VER_V1`, `RAS_TABLE_VER_V2_1`, `RAS_TABLE_VER_V3`, `NONSTOP_OVER_THRESHOLD`, `WARN_NONSTOP_OVER_THRESHOLD`, and `DISABLE_RETIRE_PAGE`. `EEPROM_RECORD_*` macros pack a 40-bit PFN plus NPS mode into `retired_row_pfn`. Structures are `ras_eeprom_table_header`, `ras_eeprom_table_ras_info`, `ras_eeprom_control`, and `eeprom_umc_record`.

## Control Flow
The header has no direct flow. It defines the state fields that implementation code mutates during init, reset, append, read, health checks, and sync.

## Dependencies
It includes `ras_sys.h` for EEPROM system callback and GPU health types, and forward-declares `ras_core_context`.

## Integration Points
`ras_eeprom.c`, `ras_eeprom_fw.c`, `ras_umc.c`, and `ras_umc_v12_0.c` use these records and threshold definitions. The same `eeprom_umc_record` is used for persistent ROM data and runtime RAM bad-page lists.

## Risks
`eeprom_umc_record` contains both serialized fields and runtime-only fields; callers must not assume `sizeof(struct eeprom_umc_record)` matches persistent record size. NPS/PFN packing is limited by masks and must be preserved across NPS conversions.

## Test/Build Signals
Build should verify packed table structs and callback types. Tests should validate record packing/unpacking macros, threshold mode handling, and compatibility between I2C EEPROM and firmware EEPROM users of `eeprom_umc_record`.
