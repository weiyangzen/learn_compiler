# Research: sources/gcc/libgfortran/generated/maxloc0_8_i4.c

## Purpose
Implements MAXLOC for `INTEGER(4)` arrays with result coordinates stored in `INTEGER(8)`. It is the 64-bit-result counterpart of the common `INTEGER(4)` specialization.

## Important APIs/Data Structures
- Entry points: `maxloc0_8_i4`, `mmaxloc0_8_i4`, `smaxloc0_8_i4`.
- Descriptors: `gfc_array_i4` source, `gfc_array_i8` destination, `gfc_array_l1` array mask.
- Working state: `count[]`, `extent[]`, `sstride[]`, `mstride[]`, `dstride`, `base`, `mbase`, `maxval` as `GFC_INTEGER_4`.
- Helper API surface comes from `libgfortran.h`, including descriptor accessors, allocation, bounds helpers, and `GFOR_POINTER_TO_L1`.

## Control Flow
- Checks rank, lazily allocates the result vector, and returns zeros for empty extents.
- The unmasked worker initializes the destination to one-based subscripts and walks the multidimensional descriptor manually.
- `back` changes tie behavior from strict-greater to greater-or-equal updates.
- Bootstrap uses `-GFC_INTEGER_4_INFINITY` or `(-GFC_INTEGER_4_HUGE-1)`.
- `mmaxloc0_8_i4` normalizes any mask kind to `LOGICAL(1)`, scans only masked-in elements, and leaves the destination at zero if no candidate is selected; `smaxloc0_8_i4` avoids scanning for a false scalar mask.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_INTEGER_4) && defined(HAVE_GFC_INTEGER_8)`.
- Depends on `libgfortran.h` and the generated MAXLOC template infrastructure.
- Includes the template's optional `QUIET_NAN` bootstrap branch.

## Integration Points
- Published via `export_proto` for libgfortran's 64-bit-result MAXLOC dispatch.
- Uses the shared descriptor ABI and logical mask conversion helper common to other specializations.

## Risks
- The file differs from `maxloc0_4_i4.c` mainly in destination ABI, so paired maintenance mistakes are possible.
- Manual counter/stride rollback is terse and hard to audit in generated code.
- Optional bounds checking means some descriptor misuse only surfaces in checked runtimes.

## Test/Build Signals
- No direct tests are defined.
- The `HAVE_GFC_*` guards and exported symbols mark build-time availability.
- Rank checks, optional bounds/mask extent checks, and explicit zero-result behavior are the local correctness indicators.
