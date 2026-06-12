# Research: sources/gcc/libgfortran/m4/iforeach-s.m4

## Purpose
`iforeach-s.m4` is a shared generator framework for array intrinsics that return index or scalar descriptor results derived from scanning character arrays. It defines reusable macro blocks for plain, masked, and scalar-mask traversal patterns.

## Important APIs/data structures
- Macro API:
  - `START_FOREACH_FUNCTION`, `START_FOREACH_BLOCK`, `FINISH_FOREACH_FUNCTION`
  - `START_MASKED_FOREACH_FUNCTION`, `START_MASKED_FOREACH_BLOCK`, `FINISH_MASKED_FOREACH_FUNCTION`
  - `FOREACH_FUNCTION`, `MASKED_FOREACH_FUNCTION`, `SCALAR_FOREACH_FUNCTION`
- Inline helper `compare_fcn` chooses `memcmp` vs `memcmp_char4`.
- Generated functions operate on `rtype` result descriptors and `atype` source descriptors with optional `gfc_array_l1` masks and optional `back` arguments.

## Control flow
- The start macros emit setup code: rank checks, result allocation/validation, stride/extent computation, and initialization of return values.
- User-supplied macro bodies are inserted inside the generated element loop.
- Finish macros emit generic multidimensional traversal logic using `count[]` and `sstride[]`, plus corresponding mask traversal for masked variants.
- Scalar-mask wrappers either forward to the plain variant or synthesize the identity result when the scalar mask is false.

## Dependencies
- Depends on surrounding templates to supply macro body fragments and type variables like `atype_name`, `rtype_name`, `name`, and optional `back_arg`.
- Generated code uses descriptor and bounds helpers from `libgfortran.h`.

## Integration points
- This scaffold underpins higher-level character-array intrinsics such as FINDLOC-like or other foreach-style operations elsewhere in the generator set.
- It centralizes descriptor traversal policy so multiple intrinsics share identical rank and mask handling.

## Risks
- The framework is macro-dense; a small change can alter many generated intrinsics simultaneously.
- Result initialization differs between plain and masked variants, so wrapper bodies must match the scaffold’s assumptions.
- Debugging generated behavior requires mapping from expanded C back to these nested M4 definitions.

## Test/build signals
- Build success across dependent templates is the first signal that macro interfaces still line up.
- Runtime tests for every intrinsic built on this scaffold are effectively regression tests for the traversal logic here.
