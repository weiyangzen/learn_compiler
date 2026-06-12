# Research: sources/linux/include/media/i2c/tvaudio.h

## Purpose
Defines legacy TV audio chip I2C addresses, input selectors, and a helper returning probe addresses.

## Important APIs/Data Structures
- I2C_ADDR_* constants list supported TV audio chips.
- TVAUDIO_INPUT_TUNER/RADIO/EXTERN/INTERN define accepted input IDs.
- tvaudio_addrs() returns a static I2C_CLIENT_END-terminated list of 7-bit probe addresses.

## Control Flow
Bridge code probes the returned address list and uses input constants to select the active audio source in the tvaudio module.

## Dependencies
- I2C_CLIENT_END must be available from I2C headers in the including source.

## Integration Points
- Used by old analog TV capture drivers with separate audio processors.

## Risks
- The address constants are written as 8-bit bus addresses and shifted in tvaudio_addrs(); consumers must not shift them again.
- The header contains duplicate address defines, so edits should avoid changing existing aliases accidentally.

## Test/Build Signals
Build tvaudio users and validate I2C probing plus tuner/radio/external/internal source selection.
