# Research: sources/gcc/libgfortran/generated/sum_c8.c

## Purpose
Implements the libgfortran specialization of the Fortran `SUM` intrinsic for `COMPLEX(8)` arrays reduced along one dimension. The file exposes `sum_c8`, `msum_c8`, and `ssum_c8` for the unmasked case, array-mask case, and scalar-mask fast path.

## Important APIs/Data Structures
- `gfc_array_c8`, `GFC_COMPLEX_8`, and `index_type` are the core runtime descriptor and element types.
- Descriptor helpers such as `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, and `GFC_DIMENSION_SET` drive rank/shape/stride handling.
- Runtime helpers include `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, `compile_options.bounds_check`, and `export_proto`.
- Temporary arrays `count`, `extent`, `sstride`, `dstride`, and `mstride` implement generic N-dimensional traversal.

## Control Flow
- `sum_c8` validates `pdim`, converts it to zero-based indexing, computes the reduced-rank descriptor, allocates `retarray` when needed, and iterates over every output coordinate while accumulating one strided source slice with `delta`.
- `msum_c8` delegates to `sum_c8` when `mask == NULL`; otherwise it normalizes the mask storage to `GFC_LOGICAL_1`, optionally checks mask extents against the source array, and only adds `*src` when the corresponding logical byte is true.
- `ssum_c8` delegates to `sum_c8` when the scalar mask is absent or true; when the scalar mask is false it only builds or validates the destination descriptor and fills every result element with zero.

## Dependencies
- Depends on `libgfortran.h` for descriptor macros, runtime type definitions, allocation helpers, and error reporting.
- Compilation is gated by `#if defined (HAVE_GFC_COMPLEX_8) && defined (HAVE_GFC_COMPLEX_8)`, which is a generated duplicate guard rather than hand-written logic.
- `HAVE_BACK_ARG` changes the internal loop/call shape generated around the plain `sum_c8` path.

## Integration Points
- Used by gfortran-generated code when lowering `SUM` over `COMPLEX(8)` arrays.
- Relies on the broader libgfortran descriptor ABI for incoming array metadata and optional runtime bounds checking.
- `msum_c8` and `ssum_c8` are alternate entry points selected by the frontend depending on mask form.

## Risks
- Accumulation stays in `GFC_COMPLEX_8`; there is no widened accumulator, so rounding and NaN/Inf propagation follow the element type.
- Correctness depends on valid caller-supplied descriptors, especially ranks, extents, and strides.
- The generated `HAVE_BACK_ARG` split suggests ABI sensitivity if declarations elsewhere stop matching the generated form.

## Test/Build Signals
- This is generated runtime code under `libgfortran/generated`, with no file-local unit tests.
- Build success depends on platform support for `GFC_COMPLEX_8` and the libgfortran runtime infrastructure.
- Explicit runtime error paths exist for bad dimensions, return-rank mismatches, unsupported logical mask sizes, and bounds-check failures.
