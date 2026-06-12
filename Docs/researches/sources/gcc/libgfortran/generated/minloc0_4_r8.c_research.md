# Research: sources/gcc/libgfortran/generated/minloc0_4_r8.c

## Purpose
- This generated runtime file specializes full-array `MINLOC` for `REAL(8)` arrays and produces one-based coordinates as `INTEGER(4)`.
- It exports the usual trio: `minloc0_4_r8`, `mminloc0_4_r8`, and `sminloc0_4_r8`.

## Important APIs/Data Structures
- `gfc_array_r8 *array` points at `GFC_REAL_8` source data through the descriptor ABI.
- `gfc_array_i4 *retarray` stores one coordinate per dimension as `GFC_INTEGER_4`.
- The generated loop state is captured in `count[]`, `extent[]`, `sstride[]`, and `mstride[]`.
- Floating sentinel macros and optional quiet-NaN support come from `libgfortran.h`.

## Control Flow
- All three routines validate rank, size or validate the output descriptor, and return zeros for empty reductions.
- `minloc0_4_r8` performs the unmasked minimum search, using `back` to choose between first and last equal minima.
- `mminloc0_4_r8` checks mask shape under bounds checking, converts the mask descriptor to byte-addressable logical values, and only reduces true entries.
- `sminloc0_4_r8` implements scalar-mask semantics with either delegation or zero fill.

## Dependencies
- `libgfortran.h` is the core dependency for descriptors, runtime allocation/error handling, floating sentinels, mask conversion, and exported prototypes.
- `<assert.h>` is a template include rather than a behavior-defining dependency.
- Compilation requires `HAVE_GFC_REAL_8 && HAVE_GFC_INTEGER_4`.

## Integration Points
- These symbols are selected by lowered Fortran `MINLOC` calls over `REAL(8)` arrays when the result kind is 4-byte integer.
- The functions interoperate with the standard libgfortran descriptor ABI and internal result allocation pattern.
- Their behavior is intentionally synchronized with the rest of the generated `minloc0` family.

## Risks
- The array-masked numeric `BACK` path again appears to advance only the data pointer in the inner loop, making mask alignment the primary risk to inspect.
- Floating-point comparisons, especially around NaNs, are partially macro-controlled and can vary by target.
- The explicit multidimensional pointer walker is concise but difficult to reason about without careful tracing.

## Test/Build Signals
- `export_proto` marks the three entry points as runtime-visible.
- Strong coverage includes `BACK` tie cases, NaNs, masks with no true elements, and strided or sectioned arrays.
- Since `REAL(8)` is common, regressions here are a good signal for whether the shared template remains healthy.
