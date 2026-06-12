# Research: sources/gcc/libgfortran/m4/in_pack.m4

## Purpose
- Generates helper routines that repack arbitrary-rank arrays into contiguous temporary storage before other intrinsics operate on them.

## Important APIs/Data Structures
- Uses `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_EXTENT`, `index_type`, and the source descriptor type inferred by `iparm.m4`.
- Exports a kind-specialized helper whose name is based on the result type code, covering logical/integer/real/complex storage sizes.
- Uses stack arrays for extents, strides, and traversal counters across up to `GFC_MAX_DIMENSIONS`.

## Control Flow
- Computes whether the input is already contiguous by comparing expected dense strides against descriptor strides.
- Returns the original `base_addr` directly on the fast path.
- Otherwise walks the source in element order and copies each element into the caller-provided contiguous buffer.

## Dependencies
- Depends on `libgfortran.h` descriptor macros and `iparm.m4` type metadata.
- Is guarded by `HAVE_<rtype>` feature macros so unsupported kinds do not emit helpers.

## Integration Points
- Called by generated intrinsic implementations that benefit from contiguous input, especially array kernels with optimized inner loops.
- Regenerated through the same GNU m4 pipeline as the rest of libgfortran’s generated C sources.

## Risks
- The contiguity test assumes frontend descriptors no longer use zero stride for scalars, as noted in the source comment.
- Incorrect dense-stride detection would either waste work or feed noncontiguous data into kernels that assume packed storage.
- The helper only repacks; buffer allocation and lifetime are external responsibilities.

## Test/Build Signals
- The direct fast-path return is a good behavioral checkpoint for tests that distinguish packed versus already contiguous descriptors.
- Build success depends on type feature macros and correct m4 filename-derived symbol naming.
