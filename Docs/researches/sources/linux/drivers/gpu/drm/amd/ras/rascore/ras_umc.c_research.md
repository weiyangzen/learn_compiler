# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_umc.c

## Purpose
`ras_umc.c` implements generic UMC bad-page handling. It logs ECC banks, converts them to EEPROM records through versioned UMC ops, reserves bad pages, loads/saves persistent records, tracks runtime bad-page lists, and exposes bad-page query/translation helpers.

## Important APIs/Data Structures
Public APIs include UMC sw/hw init/fini, PSP MCA-to-PA conversion, bad-bank logging, pending logging, bad-page load/save handling, record count/query, retired address check, and SOC PA/bank translation. State uses `struct ras_umc`, radix tree of new ECC records, pending ECC list, `ras_umc_err_data`, and `eeprom_store_record` arrays for ROM and RAM views.

## Control Flow
SW init initializes lists, radix tree, and locks. HW init reads current NPS mode from NBIO, validates VRAM type, and selects UMC v12 ops. Bad-bank logging converts a `ras_bank_ecc` to `eeprom_umc_record`, inserts it by current NPS PFN, reserves all row pages, and notifies bad-page detection. Handling bad pages drains tagged new records, adds them to ROM/RAM data, then appends only new ROM entries to firmware or I2C EEPROM. Recovery loads stored records, converts them to current NPS records, reserves memory, and rebuilds RAM state.

## Dependencies
It depends on `ras.h`, `ras_umc.h`, `ras_umc_v12_0.h`, EEPROM and firmware EEPROM APIs, PSP query address, core events, NBIO NPS mode, and kernel radix/list/mutex helpers.

## Integration Points
Core init/fini owns UMC lifecycle and EEPROM recovery. Process handling calls pending bad-bank logging. EEPROM modules query UMC bad-page counts for thresholds. PSP can provide address translation when supported.

## Risks
ROM data and RAM data represent different views and must stay synchronized. Duplicate detection is based on stored and current-NPS PFNs. Memory reservation expands one row into multiple page PFNs; conversion errors can leave records persisted but not reserved. Firmware and I2C backends have different read/update semantics.

## Test/Build Signals
Tests should cover init rejection for invalid NPS/VRAM, duplicate bad-bank logging, pending list replay, recovery from both backends, save only new entries, record-to-NPS conversion, retired address lookup, and cleanup/fini memory freeing.
