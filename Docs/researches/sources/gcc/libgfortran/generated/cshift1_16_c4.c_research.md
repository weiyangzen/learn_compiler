# Research: sources/gcc/libgfortran/generated/cshift1_16_c4.c

## Purpose
Implements the typed `CSHIFT` helper for `COMPLEX(4)` arrays with an `INTEGER(16)` shift array.

## Important APIs/Data Structures
- Entry point `cshift1_16_c4`.
- `gfc_array_c4` source/result descriptors and `gfc_array_i16` shift descriptor.
- Per-dimension strides and cached extent products for section rewinding.

## Control Flow
The caller is assumed to have performed bounds checking. The helper extracts the stride and length of the shifted dimension and builds traversal state for all non-shifted dimensions. For each output section it reads the current shift from the shift array, normalizes it into range, and copies the section with either contiguous block moves or strided element assignments. After each section, result, source, and shift pointers are rewound and advanced using a shared count/carry loop.

## Dependencies
- Requires both `HAVE_GFC_COMPLEX_4` and `HAVE_GFC_INTEGER_16`.
- Uses `<string.h>` and descriptor helpers from libgfortran.

## Integration Points
- Selected by the central `cshift1_16.c` dispatcher when element type is complex kind 4.
- Shares the same typed-helper contract as the other `cshift1_16_*` files.

## Risks
- The reduced-rank shift array must align exactly with the orthogonal sections of the data array.
- Incorrect rewind arithmetic would usually show up only after the first outer section.

## Test/Build Signals
- Build success confirms the dispatcher can target complex kind-4 helpers.
- Tests should include varying section shifts, strided descriptors, and wraparound at `len - 1`.
