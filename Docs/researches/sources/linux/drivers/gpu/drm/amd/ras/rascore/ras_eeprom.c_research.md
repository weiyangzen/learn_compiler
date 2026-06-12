# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_eeprom.c

## Purpose
`ras_eeprom.c` implements the I2C-backed persistent RAS bad-page table. It manages table discovery, creation, versioning, checksums, record append/read, threshold/RMA state, bad-channel bitmap sync, and health status for platforms where firmware EEPROM is not used.

## Important APIs/Data Structures
Public APIs include `ras_eeprom_hw_init/fini`, `ras_eeprom_reset_table`, `ras_eeprom_check_safety_watermark`, `ras_eeprom_read`, `ras_eeprom_append`, count helpers, sync, storage check, and GPU health check. Core data is `struct ras_eeprom_control`, `ras_eeprom_table_header`, `ras_eeprom_table_ras_info`, and serialized `eeprom_umc_record` records. Internal macros define table version layouts, record size, ring offsets, and NPS bits in `retired_row_pfn`.

## Control Flow
Hardware init copies config/system I2C callbacks, clamps thresholds, initializes the mutex, reads the table header, creates a new table when the tag is invalid, and configures offsets by version. Append encodes records, writes them into a circular table, updates record count/first index, recalculates checksum across header/RAS info/records, and writes metadata. Read mirrors circular wraparound. Storage checks validate checksum and threshold state.

## Dependencies
It depends on `ras_eeprom.h`, `ras.h`, platform EEPROM callbacks, reset locks from `ras_core.c`, UMC bad-page counts, and core event notifications.

## Integration Points
UMC calls read/append during bad-page load/save. Core init calls storage status and sync. Events update bad-page counts, bad-channel bitmap, and device RMA status.

## Risks
Circular table math is sensitive to `ras_fri`, wraparound, and maximum record count. Checksum coverage changes by table version. I2C transfers happen under the GPU reset lock because reset can destabilize the bus. Threshold values of `-2`, `-1`, and `0` have special behavior that must remain consistent with firmware EEPROM.

## Test/Build Signals
Tests should cover fresh table creation, V1/V2.1/V3 parsing, short I2C read/write errors, checksum failure, append wraparound, threshold transitions to BADG/RMA, and disabled retirement. Build should verify all platform callback types from `ras_sys.h` are available.
