# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-eeprom.c

## Purpose
Reads and analyzes the Hauppauge EEPROM data for PVRUSB2 devices to discover tuner type, serial number, and supported standards.

## Important APIs/Data Structures
- `pvr2_eeprom_fetch()` reads the last 128 bytes of EEPROM over the driver's I2C adapter.
- `pvr2_eeprom_analyze()` calls `tveeprom_hauppauge_analog()` and writes results into `struct pvr2_hdw`.
- `EEPROM_SIZE` is fixed at 128 bytes.

## Control Flow
The fetch helper normalizes the EEPROM address, determines 8-bit or 16-bit address mode from the low address bit, then loops in 16-byte reads over the final 128-byte window. Analysis allocates/fetches the data, invokes tveeprom parsing, traces parsed fields, stores tuner/serial/standard data in hardware state, and frees the buffer.

## Dependencies
Uses Linux I2C transfers, slab allocation, PVRUSB2 hardware internals, PVRUSB2 trace macros, and the media `tveeprom` parser.

## Integration Points
Called by the hardware initialization path when a descriptor indicates a Hauppauge ROM. Results influence tuner configuration and video-standard availability.

## Risks
Assumes the relevant data is in the last 128 bytes and that the FX2-reported address conventions are correct. Any I2C read failure aborts parsing. EEPROM address quirks are hardware-specific.

## Test/Build Signals
Runtime validation includes successful I2C reads, trace output with model/revision/serial/tuner fields, and hardware state updates (`tuner_updated`, `serial_number`, `std_mask_eeprom`).
