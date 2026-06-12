# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-agn-hw.h

## Purpose
This header contains hardware constants for older AGN/DVM-generation iwlwifi devices. It defines RTC instruction/data memory bounds and sizes, RSSI offset, retry limits, TX power target limits, EEPROM/OTP image sizes, OTP link-list limits, and queue count.

## Important APIs/Data Structures
There are no functions or structures. Important macros include `IWLAGN_RTC_INST_*`, `IWLAGN_RTC_DATA_*`, `IWL60_RTC_INST_*`, `IWL60_RTC_DATA_*`, `IWLAGN_RSSI_OFFSET`, default retry limits, `IWLAGN_TX_POWER_TARGET_POWER_MIN/MAX`, `IWLAGN_EEPROM_IMG_SIZE`, OTP image and item limits, and `IWLAGN_NUM_QUEUES`.

## Control Flow
The header has no control flow. Firmware parsing and legacy hardware setup code use these constants when assigning firmware section offsets, sizing RTC memory, reading EEPROM/OTP, and configuring queue limits.

## Dependencies
It is standalone aside from normal preprocessor arithmetic. `iwl-drv.c` uses the RTC lower-bound constants when parsing older v1/v2 firmware images and TLV images with legacy instruction/data sections.

## Integration Points
The constants integrate with firmware loading, DVM device configuration, EEPROM/OTP parsing, TX retry policy, and older transport queue setup. The file comment restricts it to hardware-related definitions.

## Risks
These values represent hardware memory maps and cannot be changed without breaking firmware load addresses or NVM parsing. The similarly named AGN and 6000-series RTC ranges differ, so consumers must select the correct family-specific constants.

## Test/Build Signals
Build coverage comes from DVM/legacy firmware parsing paths. Runtime validation should include old firmware image loading, section offset checks, EEPROM/OTP reads for 1000/2x00/6x00/6x50 families, and queue count assumptions for AGN devices.
