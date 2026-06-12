# Research: sources/gcc/libgfortran/m4/all.m4

## Purpose
`all.m4` is a compact code-generation template for the `ALL` intrinsic over logical arrays. It delegates almost all structural work to shared M4 support and contributes only the intrinsic-specific reduction semantics.

## Important APIs/data structures
- Includes `iparm.m4` for type-parameter iteration.
- Includes `ifunction_logical.m4` for the generic logical-array reduction scaffold.
- Expands `ARRAY_FUNCTION(1, init, body, tail)` with `result = 1` and an early exit when any source element is false.

## Control flow
- At generation time, the file emits one implementation per available logical representation guarded by `#if defined(HAVE_<rtype>)`.
- At runtime in the generated code, the reduction initializes the result to true, iterates elements, and breaks on the first false value.

## Dependencies
- Depends entirely on macro definitions from `iparm.m4` and `ifunction_logical.m4`.
- Relies on `libgfortran.h` through the generated C preamble.

## Integration points
- Produces concrete `ALL` intrinsic implementations that fit the descriptor conventions and export patterns expected by the rest of `libgfortran`.
- Shares the same generator framework as `ANY` and `COUNT`, so behavioral consistency comes from the common macro layer.

## Risks
- Because nearly all structure is inherited, changes in shared macros can silently change iteration order, masking, or bounds behavior for `ALL`.
- The file itself only expresses the stop condition; mistakes in macro arguments would invert semantics with little local code to inspect.

## Test/build signals
- The small size and heavy macro use indicate validation comes from generated-source compilation and intrinsic runtime tests, not direct unit coverage of the template.
- `#if defined(HAVE_<rtype>)` generation shows build output varies with configured logical kinds.
