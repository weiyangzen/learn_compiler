# Research: sources/gcc/libgfortran/m4/ifunction-s.m4

## Purpose
- Supplies generic m4 scaffolding for dimension-reducing array intrinsics over character input arrays where comparisons are string-based but the result element is not itself a character buffer.

## Important APIs/Data Structures
- Macros: `START_ARRAY_FUNCTION`, `START_ARRAY_BLOCK`, `FINISH_ARRAY_FUNCTION`, `START_MASKED_ARRAY_FUNCTION`, `FINISH_MASKED_ARRAY_FUNCTION`, `SCALAR_ARRAY_FUNCTION`, `ARRAY_FUNCTION`, `MASKED_ARRAY_FUNCTION`.
- Defines `compare_fcn`, selecting `memcmp` or `memcmp_char4` depending on character kind.
- Uses descriptor state arrays `count`, `extent`, `sstride`, `dstride` plus `string_len` and optional mask strides.

## Control Flow
- Generated functions convert the Fortran `DIM` argument to zero-based indexing, derive source and destination strides, and either allocate the result descriptor or validate a caller-supplied one.
- The traversal loops reduce one section at a time, exposing `base`, `delta`, and `len` to the caller-provided reduction body.
- Masked variants normalize logical masks and thread mask pointers through the same section-walking logic.

## Dependencies
- Requires `assert.h`, `libgfortran` descriptor helpers, and type/name metadata from `iparm.m4`.
- Assumes `memcmp_char4` exists for kind-4 character comparison.

## Integration Points
- Character-specific intrinsics such as `maxloc1s` and `minloc1s` expand through this template.
- Regeneration is driven by `regenerate.sh`, which uses GNU m4 to specialize the template per type and intrinsic name.

## Risks
- String source strides are multiplied by `string_len`; any mismatch between descriptor element semantics and character storage width would corrupt traversal.
- The template reserves many local names, so reduction bodies must respect those naming constraints or expansion will break subtly.
- Bounds and rank validation are centralized here, so regressions can affect every character-section intrinsic built on it.

## Test/Build Signals
- The file includes explicit result-rank and extent checks plus optional bounds-check calls, showing that generated users are expected to survive malformed descriptors at runtime.
- Build success depends on both GNU m4 expansion and C compilation with the expected character comparison helpers available.
