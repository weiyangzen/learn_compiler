# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_eeprom_fw.h

## Purpose
`ras_eeprom_fw.h` declares the firmware-backed EEPROM control state and API. It is the interface used by core and UMC code when persistent RAS bad-page storage is managed through MP1/SMU firmware messages rather than direct I2C EEPROM transactions.

## Important APIs/Data Structures
`struct ras_fw_eeprom_control` tracks firmware table version, threshold config/count, update-channel flag, record count, max count, table mutex, and bad-channel bitmap. The declared APIs cover feature flags, support checks, table metadata, bad-page count/address/IPID/timestamp queries, timestamp setting, table erase/reset, append/read/update, hw init/fini, storage checks, health status, and sync.

## Control Flow
The header defines callable phases: feature detection before backend selection, hardware init before bad-page load, indexed reads during recovery, append/update after new errors, and sync/status checks for notifier consumers.

## Dependencies
The header depends on types from `ras.h`, `ras_eeprom.h`, `ras_umc.h`, and GPU health enums through the include chain. It forward-uses `ras_core_context`, `eeprom_umc_record`, and `ras_bank_ecc`.

## Integration Points
`ras_core.c` switches between this API and `ras_eeprom.c`; `ras_umc.c` uses read/append/count/update operations; `ras_eeprom_fw.c` implements the declarations.

## Risks
The firmware and I2C APIs are intentionally similar but not identical: firmware read can fill `ras_bank_ecc`, while I2C read cannot. Callers must guard firmware-only helpers with `ras_fw_eeprom_supported()`.

## Test/Build Signals
Build should catch missing forward declarations through the aggregate `ras.h` include path. Tests should compare firmware and I2C backend behavior for count, sync, threshold, and bad-channel bitmap semantics.
