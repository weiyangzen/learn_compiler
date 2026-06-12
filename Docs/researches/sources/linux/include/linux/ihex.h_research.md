# Research: sources/linux/include/linux/ihex.h

## Purpose
This header defines a compact binary representation for Intel HEX firmware records and helpers to traverse, validate, and request such firmware safely.

## Important APIs/Data Structures
`struct ihex_binrec` is a packed binary record with big-endian address, big-endian length, and flexible data. `ihex_binrec_size()` returns record size, `__ihex_next_binrec()` advances to the next 4-byte-aligned record, `ihex_next_binrec()` stops at a zero-length terminator, `ihex_validate_fw()` checks the firmware image has a valid terminating record, and `request_ihex_firmware()` requests firmware then validates it before returning it.

## Control Flow
A consumer requests firmware through `request_ihex_firmware()`. The helper calls `request_firmware()`, validates by walking aligned records until a zero-length terminator at the expected end, releases invalid firmware, and returns an errno or validated firmware pointer.

## Dependencies
It depends on Linux types, firmware loading, devices, endian conversion, alignment, and error reporting.

## Integration Points
Device drivers that need non-linear or record-ordered firmware loading use these helpers rather than parsing textual Intel HEX in the kernel.

## Risks
`ihex_validate_fw()` assumes firmware size is large enough for an end record; malformed very small blobs or bad lengths must be rejected. Address and length are big-endian and packed, so direct arithmetic must use helpers.

## Test/Build Signals
Signals include drivers requesting IHEX firmware, valid/invalid firmware loading tests, error logging for malformed blobs, and sanitizer checks for record traversal bounds.
