# Research: sources/gcc/libgfortran/generated/cshift0_r16.c

## Purpose
Provides the scalar `CSHIFT` helper for `REAL(16)` arrays.

## Important APIs/Data Structures
- Entry point `cshift0_r16`.
- Descriptor stride/extent data and `memcpy` block-copy optimization.

## Control Flow
The routine optionally flattens contiguous dimensions into a blocked shift problem, otherwise it extracts offsets and extents directly from the descriptors. It normalizes the scalar shift to the section length and then performs wrapped copies section by section. Contiguous sections move in two block copies; strided ones use element-wise copying with wraparound. A shared carry loop advances across the outer dimensions.

## Dependencies
- Requires `HAVE_GFC_REAL_16`.
- Uses common libgfortran descriptor support and `<string.h>`.

## Integration Points
- Invoked under generic `CSHIFT` handling for `REAL(16)` scalar shifts.
- Presence depends on configure-time support for real kind 16.

## Risks
- Kind-16 layout differences across targets raise ABI sensitivity.
- Descriptor mismatch bugs may be silent here because shape validation is delegated to the caller.

## Test/Build Signals
- Compilation indicates configured kind-16 real support exists.
- Tests should include flattened blocked cases, strided sections, and zero/oversized shifts.
