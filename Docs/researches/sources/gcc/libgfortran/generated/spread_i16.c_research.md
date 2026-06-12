# Research: sources/gcc/libgfortran/generated/spread_i16.c

## Purpose
Implements the `SPREAD` intrinsic specialization for `GFC_INTEGER_16` inputs. It creates a result with one additional dimension and replicates each integer(kind=16) source element or scalar value across that dimension.

## Important APIs/data structures
The file defines `spread_i16` and `spread_scalar_i16`, using `gfc_array_i16` descriptors and `GFC_INTEGER_16` scalar inputs. It uses descriptor metadata macros, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, and `compile_options.bounds_check`.

## Control flow
The array version derives `rrank = srank + 1`, validates `along`, populates or checks the destination descriptor, and then iterates over source elements with explicit counters while writing `ncopies` duplicates at stride `rdelta`. The scalar version validates a rank-1 destination and repeats a single scalar input through the result.

## Dependencies
Depends on `libgfortran.h` and `<string.h>`, and is built only when `HAVE_GFC_INTEGER_16` is defined. Availability therefore depends on target support for this kind.

## Integration points
This is the 16-byte integer member of the generated libgfortran spread matrix, called from lowered `SPREAD` intrinsics for integer(kind=16) operands. It follows the same descriptor conventions as the rest of the family.

## Risks
Target portability is limited by the compile guard. Runtime hazards are the usual ones for this family: invalid insertion dimension, rank mismatches on preallocated results, and descriptor inconsistencies that break the manual counter-based traversal.

## Test/build signals
The file matches the standard generated spread template and contains no custom branches beyond kind substitution. There are no source-local tests, so meaningful signals come from guarded builds and regression cases that exercise scalar and array spreading for integer(kind=16).
