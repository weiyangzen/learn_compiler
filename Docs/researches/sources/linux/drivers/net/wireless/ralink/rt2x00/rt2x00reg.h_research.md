# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2x00reg.h

## Purpose
`rt2x00reg.h` defines shared rt2x00 register-domain enums and bitfield helper macros. It gives chip drivers common symbolic values for RX crypto status, antennas, LED modes, TSF sync, device states, IFS/TXOP, ciphers, rate modulation, firmware validation results, and typed bitfield manipulation.

## Important APIs/Data Structures
- Enums include `rx_crypto`, `antenna`, `led_mode`, `tsf_sync`, `dev_state`, `ifs`, `txop`, `cipher`, `rate_modulation`, and `firmware_errors`.
- `struct rt2x00_field8`, `struct rt2x00_field16`, and `struct rt2x00_field32` hold bit offset and mask metadata.
- `FIELD8()`, `FIELD16()`, and `FIELD32()` build field descriptors from constant masks while checking that masks are nonzero, contiguous, and fit the target type.
- `rt2x00_set_field8/16/32()` and `rt2x00_get_field8/16/32()` modify or extract field values with type checking.

## Control Flow
The compile-time field macros use `BUILD_BUG_ON`, constant mask validation, and `__builtin_choose_expr()`-based first-set-bit helpers to produce field descriptors. Runtime set/get macros clear the target mask, insert shifted values, or extract shifted field contents.

## Dependencies
The file relies on kernel compile-time assertion and type-checking macros provided by the broader Linux include environment. Its enum values are consumed by queue descriptors, chip register definitions, crypto code, firmware loading, and device-state callbacks.

## Integration Points
All listed rt2x00 source files use these types either directly or indirectly. `rt2x00mmio_regbusy_read()` and `rt2x00usb_regbusy_read()` accept `struct rt2x00_field32`; chip drivers such as RT61 use the set/get macros for CSR, BBP, RF, EEPROM, TXD, and RXD fields; queue descriptors carry `cipher`, `rate_modulation`, `ifs`, and `txop` enum values.

## Risks
Field masks must be compile-time constants for `FIELD*()` macros. Passing a value wider than the field is silently masked by `SET_FIELD`, so callers must validate semantic ranges separately. Enum numeric values often map to hardware encodings; changing them can break descriptors or register programming.

## Test/Build Signals
Build-time failures from `FIELD_CHECK` are the main safety signal for invalid register masks. Runtime signals include correct busy-bit polling, expected device state transitions, valid cipher/rate encodings in descriptors, and firmware validation paths returning the documented `FW_*` codes.
