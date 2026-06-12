# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_eeprom_fw.c

## Purpose
`ras_eeprom_fw.c` implements the firmware-managed bad-page table path. Instead of direct I2C table access, it sends MP1/SMU EEPROM messages to query table version, count, MCA address, IPID, timestamps, erase status, and update local RAS bookkeeping.

## Important APIs/Data Structures
Public APIs mirror the I2C EEPROM layer: feature detection, table query helpers, reset, safety watermark, append bookkeeping, indexed read, record update, hw init/fini, storage check, health check, and sync. State lives in `struct ras_fw_eeprom_control`, including version, thresholds, record count, max count, mutex, and bad-channel bitmap.

## Control Flow
`ras_fw_init_feature_flags()` queries MP1 for enabled features. Hardware init validates `mp1_send_eeprom_msg`, applies threshold configuration, initializes the mutex, queries table version/count, sets firmware timestamp, and caps max records at 4000. Indexed read loops through firmware records, reading MCA address, IPID, and timestamp, then uses UMC IPID parsing to fill `eeprom_umc_record` or `ras_bank_ecc`. Append only updates local counters/bitmaps and threshold state because firmware owns persistence.

## Dependencies
It depends on `ras.h`, MP1 system callbacks, SMU message ids, UMC IP functions, EEPROM threshold constants, and core event notification.

## Integration Points
`ras_core.c` chooses this path when `RAS_CORE_FW_FEATURE_BIT__RAS_EEPROM` is set. `ras_umc.c` loads/saves bad pages through this API, and `ras_eeprom_fw.h` exposes it to the rest of the RAS core.

## Risks
Firmware count updates are asynchronous; `ras_fw_eeprom_update_record()` polls and retries. Missing MP1 callbacks make initialization fail. `ras_fw_eeprom_check_safety_watermark()` does not first compare count before warning behavior, so caller context matters. Local record count must stay synchronized with firmware count.

## Test/Build Signals
Tests should simulate `-EBUSY` count polling, timeout, 64-bit MCA/IPID split reads, threshold crossing, firmware erase result errors, and missing UMC `mca_ipid_parse`. Build should validate all SMU message identifiers are defined.
