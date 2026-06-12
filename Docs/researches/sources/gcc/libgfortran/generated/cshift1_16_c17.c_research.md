# Research: sources/gcc/libgfortran/generated/cshift1_16_c17.c

## Purpose
Implements per-section `CSHIFT` for `COMPLEX(17)` arrays driven by an `INTEGER(16)` shift array.

## Important APIs/Data Structures
- Entry point `cshift1_16_c17`.
- `gfc_array_c17` source/result descriptors and `gfc_array_i16` shift descriptor.
- Cached extent-stride products used for rewinding after each completed section.

## Control Flow
The helper maps `DIM` to zero-based indexing, extracts shifted-axis strides and lengths, and records the section traversal metadata for result, source, and shift arrays. It then iterates over each section, reading one shift value per section from the reduced-rank shift array. Each shift is normalized and applied by either two `memcpy` block moves for contiguous data or wrapped element-wise copying for strided layouts. The section traversal advances all three pointers in lockstep.

## Dependencies
- Compiled under `HAVE_GFC_COMPLEX_17` and `HAVE_GFC_INTEGER_16`.
- Uses runtime descriptor macros and `<string.h>`.

## Integration Points
- One of the typed dispatch targets selected by `cshift1_16.c`.
- Extends `CSHIFT` support to the nonstandard complex kind 17.

## Risks
- Nonstandard kind-17 support may expose target-specific ABI issues.
- Section-to-shift-array alignment is easy to break if descriptor rank assumptions change.

## Test/Build Signals
- Successful compilation and linkage are strong signals that kind-17 complex support is coherent.
- Tests should emphasize per-section differing shifts and edge cases around large positive/negative shifts.
