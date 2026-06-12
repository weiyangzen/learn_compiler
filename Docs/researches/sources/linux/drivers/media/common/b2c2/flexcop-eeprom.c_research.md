# Research: sources/linux/drivers/media/common/b2c2/flexcop-eeprom.c

## Purpose
This file implements EEPROM access and MAC-address validation for B2C2 FlexCop devices.

## Important APIs/Data Structures
It uses the low-level I2C `struct adapter` abstraction and `struct flexcop_device`. Important helpers include EEPROM key read/write routines, `flexcop_eeprom_read`, `calc_lrc`, `flexcop_eeprom_request`, `flexcop_eeprom_lrc_read`, and the exported `flexcop_eeprom_check_mac_addr`.

## Control Flow
The code reads EEPROM data through FlexCop I2C requests, optionally performs LRC validation, extracts MAC address information, and stores the result in `fc->dvb_adapter.proposed_mac`. `flexcop_eeprom_check_mac_addr` chooses normal or extended EEPROM layouts and warns/errors when validation or reads fail.

## Dependencies
It depends on `flexcop-common.h`, the FlexCop I2C request path, EEPROM layout conventions, and DVB adapter storage for the proposed MAC address.

## Integration Points
The B2C2 common initialization flow can call `flexcop_eeprom_check_mac_addr` to populate adapter identity before network/DVB registration. It is linked into `b2c2-flexcop.o` by the local Makefile.

## Risks
EEPROM parsing depends on fixed offsets and LRC behavior. Bad EEPROM data, I2C failures, or unsupported layout selection can leave the adapter without a valid MAC address. Some write helpers are present but normal runtime code primarily reads.

## Test/Build Signals
Build success verifies FlexCop I2C symbols and common headers are available. Runtime signals include logged MAC address discovery, successful LRC reads, and no I2C request failures during device initialization.
