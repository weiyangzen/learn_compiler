# Research: sources/gcc/libgfortran/m4/ifindloc0.m4

## Purpose
`ifindloc0.m4` is the shared implementation template for rank-preserving `FINDLOC` without a `DIM` argument. Parameter files define signatures and comparison expressions; this file emits the full multidimensional search algorithm for plain, masked, and scalar-mask variants.

## Important APIs/data structures
- Consumes M4 macros `header1`, `header2`, `header3`, `comparison`, `len_arg`, and `base_mult`.
- Uses `gfc_array_index_type` results, descriptor stride/extent macros, `xmallocarray`, and bounds helpers.
- Handles mask arrays via `GFOR_POINTER_TO_L1` and `GFC_DESCRIPTOR_STRIDE_BYTES`.

## Control flow
- The plain variant allocates or validates a rank-1 result array whose length equals the source rank, initializes all indices to zero, then performs either forward or reverse traversal across the full array until a match is found.
- The masked variant parallels the same search but advances both source and mask descriptors, honoring only true mask elements.
- The scalar-mask variant either forwards to the plain search when the scalar mask is true or returns a zero-filled result immediately.

## Dependencies
- Includes `libgfortran.h` and `assert.h`.
- Depends on the parameterizing wrapper files for actual function signatures and comparison logic.

## Integration points
- Wrapper templates such as `findloc0.m4` and `findloc0s.m4` reuse this body for numeric/logical and character data.
- The generated routines implement the runtime behavior of `FINDLOC(array, value [, mask] [, back])` when no `DIM` argument is present.

## Risks
- Traversal logic is hand-rolled and rank-generic, so off-by-one errors can affect returned coordinates subtly.
- Mask handling depends on runtime logical-kind normalization through `GFOR_POINTER_TO_L1`.
- Because character and non-character cases share this template, `base_mult` must remain correct for storage stepping.

## Test/build signals
- Good tests should cover forward/backward search, empty extents, masks of different logical kinds, and character storage widths via the parameter wrappers.
- The template’s heavy dependence on wrapper-defined macros makes successful expansion/compilation an important build signal.
