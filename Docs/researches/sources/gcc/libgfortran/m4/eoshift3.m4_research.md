# Research: sources/gcc/libgfortran/m4/eoshift3.m4

## Purpose
`eoshift3.m4` generates the `EOSHIFT` implementation variant that accepts an array-valued `BOUND` argument. It extends the `eoshift1` logic by tracking a parallel descriptor for per-section fill values.

## Important APIs/data structures
- Internal generic helper `eoshift3(...)`.
- Exported wrappers `eoshift3_<atype_kind>`, `_char`, and `_char4`.
- Byte-stride arrays for result/source/shift/bound descriptors: `rstride`, `sstride`, `hstride`, `bstride`.

## Control flow
- The helper allocates or validates the result descriptor, validates shift extents, then computes traversal metadata for all relevant descriptors.
- Each section loads one shift value, clamps its magnitude, copies surviving data from the source section, and fills vacated elements from the current bound element when `bound` is present.
- If `bound` is null, wrappers provide default zero or blank filler patterns.
- Nested counter logic advances all four descriptor pointers together across the non-shift dimensions.

## Dependencies
- Includes `libgfortran.h`, `string.h`, and `iparm.m4`.
- Uses runtime descriptor helpers, `size0`, allocation, and bounds-check facilities.

## Integration points
- This is the array-bound counterpart to `eoshift1.m4`; both expose compatible public names differentiated by argument shape.
- Character wrappers maintain hidden-length ABI compatibility.

## Risks
- `bptr` is advanced in lockstep with other section pointers, so descriptor-rank or stride mismatches would corrupt fill data selection.
- The helper allocates `ret->base_addr` twice in the current template body before assignment settles; that is a notable code-generation smell worth verifying in emitted sources.
- Array-valued `BOUND` plus array-valued `SHIFT` creates a high-dimensional synchronization problem that is hard to reason about without targeted tests.

## Test/build signals
- Build coverage should confirm matching prototypes and call signatures with the public declarations.
- Runtime tests should cover scalar/default fill, array fill, positive and negative shifts, and noncontiguous descriptors.
