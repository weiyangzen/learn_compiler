# Research: sources/gcc/libgfortran/generated/cshift1_16_c10.c

## Purpose
Implements the typed `CSHIFT` helper for `COMPLEX(10)` arrays when the `SHIFT` argument is an `INTEGER(16)` array of per-section shift values.

## Important APIs/Data Structures
- Entry point `cshift1_16_c10`.
- Source, destination, and shift-array descriptors: `gfc_array_c10`, `gfc_array_i16`.
- Per-dimension stride/extents plus cached products `rs_ex`, `ss_ex`, and `hs_ex` for section rewinding.

## Control Flow
The function assumes the caller already handled bounds checks. It computes the shifted-axis stride and all outer section strides for source, destination, and shift arrays. For each section it reads the current shift value from `hptr`, normalizes it into `[0, len)`, and then performs the wrapped copy. Contiguous sections use two `memcpy` calls; strided sections use element-wise assignment from the shifted source start and then wrap to the beginning. The manual counter updates all three pointers section by section.

## Dependencies
- Built only when both `HAVE_GFC_COMPLEX_10` and `HAVE_GFC_INTEGER_16` are defined.
- Uses `<string.h>` and libgfortran descriptor helpers.

## Integration Points
- Dispatched from `cshift1_16.c` for `COMPLEX(10)` element arrays.
- The shift descriptor rank is one less than the data array rank, matching `CSHIFT` semantics.

## Risks
- Per-section shift alignment with the reduced-rank shift array is subtle and depends on correct `hstride` handling.
- Zero-length shifted dimensions would make modulo normalization sensitive, so caller shape validation matters.

## Test/Build Signals
- Link-time success with `cshift1_16.c` shows the typed dispatch path is wired correctly.
- Tests should cover varying shifts per section, contiguous and strided arrays, and negative shift values.
