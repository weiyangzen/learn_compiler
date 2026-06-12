# Research: sources/linux/drivers/net/ethernet/sfc/bitfield.h

## Purpose
- Provides Solarflare EFX bitfield helper types and macros for manipulating little-endian 32-bit, 64-bit, and 128-bit hardware fields.
- Abstracts register/descriptor field extraction, population, modification, formatting, and static initialization across 32-bit and 64-bit hosts.

## Important APIs/Data Structures
- `efx_dword_t`, `efx_qword_t`, and `efx_oword_t` are little-endian union wrappers over 32-bit, 64-bit, and 128-bit hardware quantities.
- Field metadata macros such as `EFX_LOW_BIT(field)`, `EFX_WIDTH(field)`, and `EFX_HIGH_BIT(field)` consume conventionally named `<FIELD>_LBN` and `<FIELD>_WIDTH` constants.
- `EFX_MASK64()` and `EFX_MASK32()` create width masks without overflowing at full native width.
- `EFX_*_FIELD*()` macros extract named fields from dword/qword/oword values, choosing 64-bit or 32-bit paths based on host word size.
- `EFX_POPULATE_*()` and numbered helper wrappers populate oword/qword/dword values from up to 19 field/value pairs, padding with `EFX_DUMMY_FIELD`.
- `EFX_SET_*_FIELD*()` macros modify existing fields in populated values.
- `EFX_ZERO_*()`, `EFX_SET_*()`, `EFX_*_IS_ZERO()`, `EFX_*_IS_ALL_ONES()`, `EFX_AND_*()`, `EFX_OR_OWORD()`, `EFX_INVERT_OWORD()`, and format/value macros support common register operations and diagnostics.

## Control Flow
- This header is macro-only; all behavior is expanded at compile time into endian conversions, shifts, masks, and assignments.
- Extraction splits requested bit ranges across 32-bit or 64-bit little-endian storage elements, then masks the final result.
- Population computes per-element contributions for each field/value pair and writes little-endian words into the target union.
- Read-modify-write helpers clear an in-place mask and OR in newly encoded values for the target bit range.

## Dependencies
- Uses kernel integer and endian types/functions such as `u32`, `u64`, `__le32`, `__le64`, `cpu_to_le32()`, `cpu_to_le64()`, `le32_to_cpu()`, `le64_to_cpu()`, `dma_addr_t`, and `BITS_PER_LONG`.
- Requires users to define field constants with `_LBN` and `_WIDTH` suffixes.
- Integrated throughout the SFC driver family for register, descriptor, and firmware protocol field handling.

## Integration Points
- The SFC Makefile builds many objects that likely include this header directly or indirectly for NIC register and descriptor manipulation.
- Format macros support debug logging of EFX dword/qword/oword values.
- `EFX_DMA_TYPE_WIDTH()` helps field definitions involving `dma_addr_t` avoid shift warnings when DMA addresses are narrower than field widths.
- `EFX_OWORD32()` provides a static initializer for four 32-bit little-endian words.

## Risks
- The macros evaluate some arguments multiple times; callers should avoid side-effecting expressions in field/value arguments.
- Incorrect `_LBN`/`_WIDTH` definitions can generate silently wrong masks and shifts.
- Large variadic populate macros are hard to debug when a field/value pair count is wrong.
- The helpers assume little-endian hardware layout; using them for native-endian data would produce incorrect results.

## Test/Build Signals
- Build failures catch missing field metadata, invalid pair counts, and type/header availability.
- Runtime validation is indirect through correct NIC register programming, descriptor interpretation, firmware command fields, and diagnostic output.
- Cross-builds on 32-bit and 64-bit hosts exercise different extraction/population macro paths.
