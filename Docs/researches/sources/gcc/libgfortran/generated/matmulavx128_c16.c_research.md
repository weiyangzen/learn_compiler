# Research: sources/gcc/libgfortran/generated/matmulavx128_c16.c

## Purpose
This generated libgfortran source implements AVX128-specific `MATMUL` kernels for `COMPLEX(16)` arrays. It supplies architecture-specialized worker functions rather than a global dispatcher, targeting environments where AVX128 plus FMA3 or FMA4 should be preferred for double-complex multiplication.

## Important APIs/data structures
- `matmul_c16_avx128_fma3(...)` and `matmul_c16_avx128_fma4(...)`: specialized entry points with CPU target attributes.
- `gfc_array_c16`: descriptor for `COMPLEX(16)` operands/results.
- `blas_call`: callback type matching complex-16 GEMM.
- Descriptor/runtime support from `libgfortran.h`: extent/stride/rank accessors, dimension setters, allocation helpers, and runtime error reporting.
- Blocked-kernel locals: temporary packed buffer `t1`, panel-size bookkeeping (`isec`, `jsec`, `lsec`, `uisec`, `ujsec`, `ulsec`), and unrolled complex accumulators.

## Control flow
The FMA3 and FMA4 functions are parallel copies of the same generated algorithm. They begin by asserting operand rank assumptions, then either allocate the result descriptor or validate its extents under bounds checking. Rank-1 operands are normalized into implicit row or column matrices by adjusting logical dimensions and synthetic strides.

After setup, the code computes `xcount`, `ycount`, and `count`, validates that `A`'s inner dimension matches `B`'s first extent, and tries BLAS when contiguity and problem size justify it. For complex values, BLAS transpose flags can become conjugate-transpose depending on `try_blas`.

The non-BLAS path is organized by memory layout. The fastest path packs `A` into a temporary `t1` buffer in 256-element slabs, then updates `C` using heavily unrolled `4x4` tiles when `rxstride`, `axstride`, and `bxstride` are all 1 and `B` is rank 2. Simpler branches cover transpose-friendly contiguous cases, vector-matrix multiplication, accumulation into zeroed `C` when column-major traversal is beneficial, and a final generic dot-product nest.

## Dependencies
- `libgfortran.h`, `<string.h>`, `<assert.h>`.
- Build guards `HAVE_GFC_COMPLEX_16`, `HAVE_AVX`, `HAVE_AVX128`, and the corresponding FMA feature macro.
- Optional BLAS implementation supplied through the `gemm` callback pointer.

## Integration points
- Participates in the broader libgfortran MATMUL specialization set for complex double precision.
- Uses the common descriptor ABI and runtime allocation/error helpers shared across libgfortran intrinsics.
- Serves as the complex-16 counterpart to the AMD AVX128 paths referenced by higher-level dispatch code elsewhere in generated MATMUL sources.

## Risks
- This file contains two near-identical large functions, so any bug fix must be mirrored across both specializations or regenerated correctly.
- Temporary packing buffer sizing (`a_sz * 256 + b_dim1`) and 256-panel assumptions are performance-driven and sensitive to indexing correctness.
- The file assumes build-time feature detection is accurate; wrong macro combinations would expose symbols that the target CPU cannot execute safely.
- Non-unit or unusual strides fall through to slower scalar loops, which preserves semantics but may create hard-to-predict performance cliffs.

## Test/build signals
- Only compiled when `COMPLEX(16)` runtime support is enabled.
- Distinct symbols for FMA3 and FMA4 indicate multiversioning by compilation unit rather than runtime dispatch within this file.
- Expected runtime signals are the same as sibling MATMUL kernels: descriptor allocation on null outputs, `runtime_error` on shape mismatches, and early BLAS return for large contiguous inputs.
