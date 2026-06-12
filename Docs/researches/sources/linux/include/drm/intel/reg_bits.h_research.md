# Research: sources/linux/include/drm/intel/reg_bits.h

## Purpose
Defines Intel register bit, mask, field-prep, field-get, and masked-write helper macros with extra compile-time validation.

## Important APIs/Data Structures
Important APIs are `REG_GENMASK*`, `REG_BIT*`, `REG_FIELD_PREP8`, `REG_FIELD_PREP16`, `REG_FIELD_PREP`, `REG_FIELD_GET*`, `REG_FIELD_MAX`, `REG_MASKED_FIELD`, `REG_MASKED_FIELD_ENABLE`, and `REG_MASKED_FIELD_DISABLE`.

## Control Flow
Callers define masks and then pack values with `REG_FIELD_PREP*`, extract values with `REG_FIELD_GET*`, or compose hardware masked-write values where upper bits select the written field and lower bits carry the value.

## Dependencies
Depends on Linux bitfield helpers such as `GENMASK_U*`, `BIT_U*`, `FIELD_PREP`, `FIELD_GET`, and compile-time assertion support.

## Integration Points
This header is foundational for Intel MMIO register headers, including interrupt, pcode, and misc register definitions in this work item.

## Risks
The helpers intentionally assert on non-contiguous masks or values too large for the field. Bypassing them can hide truncation; using the wrong width variant can also truncate values.

## Test/Build Signals
Build signals are compile-time assertion failures for invalid masks/values. Runtime signals are correct bitfield programming and masked register writes.
