# Research: sources/gcc/libgfortran/m4/ifunction.m4

## Purpose
- Defines the core m4 template for dimension-reducing array intrinsics over non-character data, handling result allocation, section traversal, and optional masking.

## Important APIs/Data Structures
- Key macros: `START_ARRAY_FUNCTION`, `START_ARRAY_BLOCK`, `FINISH_ARRAY_FUNCTION`, `START_MASKED_ARRAY_FUNCTION`, `FINISH_MASKED_ARRAY_FUNCTION`, `SCALAR_ARRAY_FUNCTION`, `ARRAY_FUNCTION`, `MASKED_ARRAY_FUNCTION`.
- Uses descriptor arrays `extent`, `sstride`, `dstride`, optional `mstride`, and type metadata from `iparm.m4`.
- Supports optional `HAVE_BACK_ARG` handling for intrinsics whose tie-breaking depends on a `back` argument.

## Control Flow
- Generated functions compute the reduced rank from `DIM`, derive source extents before and after the reduced dimension, and either allocate the destination or validate a supplied descriptor.
- The traversal framework iterates each reduced section, initializes a caller-supplied accumulator, and advances source/destination pointers with nested count arrays.
- Masked variants add mask extent checks, mask storage normalization, and a per-section `mbase`/`mdelta` view for reduction bodies.

## Dependencies
- Relies on `libgfortran` descriptor helpers, bounds-check callbacks, and type naming from `iparm.m4`.
- Generated functions depend on symbols such as `runtime_error`, `xmallocarray`, and `GFOR_POINTER_TO_L1`.

## Integration Points
- This template underpins many generated numeric/logical reductions including `sum`, `product`, `maxval`, `minval`, `maxloc1`, and `minloc1`.
- `regenerate.sh` uses it as one of the central expansion sources for `generated/*.c`.

## Risks
- Descriptor allocation and validation rules are centralized here, so a bug in rank or extent math propagates widely.
- Manual pointer arithmetic over arbitrary-rank descriptors is fragile around zero extents and noncontiguous arrays.
- The reserved local-name contract between this file and expansion bodies is easy to violate during future template edits.

## Test/Build Signals
- The template emits runtime extent/rank diagnostics and exports public-entry prototypes, which indicates broad runtime coverage in libgfortran builds.
- Successful use requires m4 expansion with matching filename conventions so `iparm.m4` can infer the right types and symbol names.
