# Research: sources/linux/include/linux/bitfield.h

## Purpose
This header provides type-aware helpers for encoding, extracting, validating, and modifying bitfields in integer registers and endian-specific integer types.

## Important APIs/Data Structures
Core macros include `FIELD_MAX()`, `FIELD_FIT()`, `FIELD_PREP()`, `FIELD_PREP_CONST()`, `FIELD_GET()`, `FIELD_MODIFY()`, `field_prep()`, and `field_get()`. It also generates typed helpers such as `u32_encode_bits()`, `u32_get_bits()`, `le32_replace_bits()`, and matching big-endian/little-endian variants. Internal compile-time checks validate nonzero, contiguous masks and value fit.

## Control Flow
Constant-mask paths run build-time checks and fail compilation on invalid masks or overflow. Dynamic-mask `field_prep()` and `field_get()` compute shifts at runtime. Typed endian helpers convert to/from CPU order around bit operations.

## Dependencies
It depends on bit operations, build bug helpers, type checking, endian conversion helpers, and compiler diagnostics.

## Integration Points
Device drivers, register programming, hardware descriptors, protocol fields, and packed metadata code use these helpers to avoid open-coded shifts and masks.

## Risks
Risks include non-contiguous masks, values wider than fields, signed type surprises, dynamic masks that bypass stronger constant checks, and endian helper misuse.

## Test/Build Signals
Build-time failures for invalid masks are expected protection. Unit coverage should include constant and dynamic masks, overflow attempts, endian helper encode/get/replace, and `FIELD_MODIFY()` pointer updates.
