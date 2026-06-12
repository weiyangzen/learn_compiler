# Research: sources/linux/drivers/accel/amdxdna/amdxdna_error.h

## Purpose
- Defines the bit-level encoding for AMD XDNA AIE fatal error identifiers and compact extra location data.

## Important APIs/Data Structures
- Fixed class fields: `AMDXDNA_ERR_DRV_AIE`, `AMDXDNA_ERR_SEV_CRITICAL`, `AMDXDNA_ERR_CLASS_AIE`.
- Bit masks: `AMDXDNA_ERR_NUM_MASK`, `AMDXDNA_ERR_DRV_MASK`, `AMDXDNA_ERR_SEV_MASK`, `AMDXDNA_ERR_MOD_MASK`, `AMDXDNA_ERR_CLASS_MASK`.
- Enumerations: `enum amdxdna_error_num`, `enum amdxdna_error_module`.
- Encoding macros: `AMDXDNA_ERROR_ENCODE()` and `AMDXDNA_EXTRA_ERR_ENCODE()`.

## Control Flow
- This header is declarative only. Callers build a 64-bit error code by packing number, driver, severity, module, and class, then optionally a second packed value for row and column coordinates.

## Dependencies
- Depends only on generic Linux bitfield and bit-mask helpers.
- Intended for consumption by AIE error-reporting code in the AMD XDNA backend.

## Integration Points
- Provides a common encoding format so firmware-health, telemetry, or async-error paths can emit structured hardware failures without open-coded shifts.

## Risks
- The encoded values are effectively an ABI for diagnostics. Reassigning numbers or modules would break downstream decoding tools or logs.
- Because the macros are compact, misuse can silently produce plausible but wrong composite error values.

## Test/Build Signals
- Build signals: successful macro expansion and enum usage in any future error-reporting code.
- Runtime signals: stable, decodable fatal error numbers and row or column coordinates in hardware health reports.
