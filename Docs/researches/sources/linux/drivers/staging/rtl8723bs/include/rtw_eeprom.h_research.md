# Research: sources/linux/drivers/staging/rtl8723bs/include/rtw_eeprom.h

## Purpose
Defines EEPROM constants, customer IDs, and `struct eeprom_priv`, which stores loaded EEPROM/EFUSE identity, MAC, channel plan, customer, SDIO, and CIS data.

## Important APIs/Data Structures
Constants cover EEPROM sizes, opcodes, country codes, CIS sizes, and `RTL8712_EEPROM_ID`. The customer-ID enum lists many OEM/platform identifiers. `struct eeprom_priv` stores autoload/file/MAC failure flags, `EepromOrEfuse`, permanent MAC, channel plan, customer ID, raw `efuse_eeprom_data`, voltage/RF gain fields, SDIO setting, OCR, and CIS tuples.

## Control Flow
HAL startup loads EEPROM/EFUSE contents, records failures and defaults, populates MAC/channel/customer data, and exposes this state through adapter EEPROM private data. Other code uses helper macros from `hal_intf.h` to test boot source and get the EEPROM private object.

## Dependencies
Depends on driver integer aliases and constants such as `EEPROM_MAX_SIZE`. Ties to `hal_pg.h`, `rtw_efuse.h`, and `rtl8723b_hal.h` parsing functions.

## Integration Points
Feeds MAC configuration, regulatory/channel plan, board/customer behavior, RF gain calibration, and SDIO CIS handling.

## Risks
Raw EEPROM arrays require exact offsets. Customer ID can change LED/regulatory/behavioral quirks. Autoload failure fallback must not expose invalid MAC or unsafe channel plans.

## Test/Build Signals
Runtime signals include correct permanent MAC, channel plan, customer ID, CIS values, and fallback behavior on autoload failure.
