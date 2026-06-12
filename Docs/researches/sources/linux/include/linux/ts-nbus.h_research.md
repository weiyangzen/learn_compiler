# Research: sources/linux/include/linux/ts-nbus.h

## Purpose
This header declares a minimal read/write interface for Technologic Systems NBUS access.

## Important APIs/data structures
- `struct ts_nbus` is an opaque bus/controller object.
- `ts_nbus_read()` reads a 16-bit value from an 8-bit address.
- `ts_nbus_write()` writes a 16-bit value to an 8-bit address.

## Control flow
NBUS clients receive or hold a `struct ts_nbus *`, issue address-based reads or writes, and check integer return codes for bus errors.

## Dependencies
The header has no explicit includes but requires integer types such as `u8` and `u16` from surrounding kernel headers.

## Integration points
It integrates TS board support and device drivers that communicate through the NBUS abstraction.

## Risks
The opaque type gives no lifetime or locking guidance, so callers must follow the provider's ownership rules. Address/value width is fixed and must match the hardware protocol.

## Test/build signals
Signals include client drivers compiling with the declarations and hardware or emulated transactions returning expected 16-bit register values.
