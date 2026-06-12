# Research: sources/gcc/libgfortran/generated/matmul_c16.c

## Purpose

This file implements the libgfortran runtime `MATMUL` intrinsic for `GFC_COMPLEX_16` elements. It performs shape normalization, optional result allocation, runtime shape validation, optional BLAS delegation, and several CPU-specific or generic multiplication kernels behind one exported entry point. Structurally it mirrors the complex-10 implementation, but all data movement and accumulation are specialized to the wider `GFC_COMPLEX_16` scalar type and its associated descriptor type.

## Important APIs and Data Structures

- `void matmul_c16(gfc_array_c16 *retarray, gfc_array_c16 *a, gfc_array_c16 *b, int try_blas, int blas_limit, blas_call gemm)`: exported symbol for complex-16 `MATMUL`.
- `typedef void (*blas_call)(...)`: BLAS GEMM callback type, specialized here on `GFC_COMPLEX_16` pointer parameters.
- `gfc_array_c16`: libgfortran descriptor type used for operand/result addressing and shape metadata.
- `GFC_COMPLEX_16`: scalar complex type used for the destination, partial sums, blocked-kernel temporaries, and BLAS scalar arguments `one` and `zero`.
- Descriptor/array helpers from `libgfortran.h`:
  - `GFC_DESCRIPTOR_RANK`
  - `GFC_DESCRIPTOR_EXTENT`
  - `GFC_DESCRIPTOR_STRIDE`
  - `GFC_DIMENSION_SET`
  - `size0`
- Runtime utilities:
  - `xmallocarray`
  - `runtime_error`
  - `compile_options.bounds_check`
  - `export_proto` / `internal_proto`
- Implementations contained or referenced by this file:
  - `matmul_c16_avx`
  - `matmul_c16_avx2`
  - `matmul_c16_avx512f`
  - `matmul_c16_avx128_fma3`
  - `matmul_c16_avx128_fma4`
  - `matmul_c16_vanilla`

## Control Flow

1. Runtime dispatch:
   - `matmul_c16` uses a static cached function pointer `matmul_p`.
   - On the first call it selects a kernel based on CPU vendor and available instruction-set support.
   - Intel preference order is AVX512F, then AVX2+FMA, then AVX.
   - AMD preference order is AVX128 FMA3, then AVX128 FMA4, when those optional helpers are compiled in.
   - The selected function is cached using relaxed atomics and reused for later calls.

2. Result setup and bounds checks:
   - Each implementation starts by asserting that at least one operand has rank 2.
   - If the result descriptor has no storage yet, its bounds are synthesized from the operands and memory is allocated.
   - If storage already exists and bounds checking is active, the implied result extents are compared against the descriptor extents and mismatches raise `runtime_error`.

3. Rank coercion and shape derivation:
   - Rank-1 `a` is interpreted as a row matrix with `xcount = 1`.
   - Rank-1 `b` is interpreted as a column matrix with `ycount = 1`.
   - The code extracts `axstride`, `aystride`, `bxstride`, `bystride`, `rxstride`, `rystride`, `count`, `xcount`, and `ycount`.
   - If `count` does not match `extent(b,0)`, the function raises a contraction-dimension error unless both extents are zero.

4. Optional BLAS path:
   - If the caller enabled `try_blas`, the arrays satisfy simple contiguity requirements, and the operation volume exceeds the cubic threshold derived from `blas_limit`, the code calls the supplied GEMM function.
   - `lda`, `ldb`, and `ldc` are derived from descriptor strides.
   - `transa` and `transb` are selected from `"N"`, `"T"`, or `"C"` based on strides and `try_blas` flag bits.
   - If GEMM is used, the function returns immediately.

5. Blocked kernel for contiguous layouts:
   - When result, `A`, and `B` are all contiguous in their first dimension and `b` is rank 2, the file uses a blocked algorithm derived from an older superscalar GEMM design.
   - The destination matrix is explicitly zeroed.
   - A scratch buffer `t1` is allocated, sized from stride-derived heuristics and capped at 65536 elements.
   - The code tiles over `j` by 512, `l` by 256, and `i` by 256, packs tiles of `A`, and computes 4x4 micro-kernel style updates with scalar accumulators `f11`..`f44`.
   - Tail handling covers leftover `i`, `j`, and `l` extents.

6. Generic fallback loops:
   - If `rxstride == 1 && aystride == 1 && bxstride == 1`, the file uses compact dot-product loops that are efficient for contiguous inner dimensions.
   - Rank-1 `a` gets a dedicated matrix-vector path.
   - If `axstride < aystride`, the function zeroes the output and performs accumulation in `y,n,x` order, matching the non-transposed-friendly access pattern described in the file header comments.
   - Otherwise the fallback computes one destination element per inner-product accumulation.

## Dependencies

- `libgfortran.h` supplies the essential array descriptor ABI, scalar typedefs, export macros, allocation helpers, compile-option globals, and runtime error machinery.
- `<assert.h>` is used for precondition checks and BLAS callback validation.
- `<string.h>` is included, although this file’s visible logic does not make an obvious direct call into it.
- Architecture and type availability are controlled by build macros:
  - `HAVE_GFC_COMPLEX_16`
  - `HAVE_AVX`
  - `HAVE_AVX2`
  - `HAVE_AVX512F`
  - `HAVE_FMA3`
  - `HAVE_FMA4`
  - `HAVE_AVX128`
- GCC CPU-detection builtins are a hard dependency for the multi-version dispatcher on supported x86 targets.

## Integration Points

- The file is part of generated libgfortran runtime support and is expected to match compiler-generated calls for complex-16 `MATMUL`.
- The BLAS interface is intentionally indirect: the caller decides whether BLAS is attempted, what size threshold applies, and which GEMM implementation to call.
- Result allocation semantics assume the surrounding runtime honors descriptor conventions such as null `base_addr` for deferred allocation.
- The specialized AMD AVX128 helper symbols are integration points with external generated or hand-written implementations not present in this file.
- The dispatcher is x86-centric, as indicated by the CPU-vendor comments and builtin usage, so portability relies on build-system guards falling back to the vanilla implementation on unsupported targets.

## Risks

- This is a generated file with substantial code duplication across specialized kernels and the plain fallback. Any manual change risks divergence from the generator or inconsistent fixes across variants.
- The blocked kernel’s indexing is dense and difficult to inspect manually; subtle correctness bugs in remainder handling or packing offsets would be easy to miss without dedicated tests.
- The temporary buffer sizing heuristic depends on stride-derived values and a hard cap. That improves bounded allocation size but makes reasoning about worst-case locality and packing behavior less transparent.
- The BLAS handoff depends on correct transpose/conjugate flag selection from stride metadata and `try_blas` bits. A caller that misuses those bits could get numerically wrong semantics even though the runtime path itself is behaving as written.
- CPU dispatch is vendor-specific and preference-ordered. A future CPU with unexpected performance characteristics but matching feature bits could receive a suboptimal kernel.
- Allocation for `t1` uses raw `malloc` without visible local failure handling.

## Test and Build Signals

- Positive build signal: the top-level `#if defined(HAVE_GFC_COMPLEX_16)` guard shows the build system explicitly enables this file only when the corresponding complex precision is supported.
- Positive build signal: each optimized path carries target attributes and feature guards, which is a strong signal that the generator/build expects one source to produce multiple ISA-specific entry points safely.
- Positive runtime signal: descriptor-based extent checks and explicit contraction-dimension validation provide clear failure behavior for malformed or mismatched operands.
- Positive runtime signal: the vanilla kernel duplicates the complete algorithm, so functional behavior does not depend on AVX, AVX2, AVX512F, AMD FMA helpers, or BLAS being available.
- Risk signal: there are no embedded test hooks, no debug counters, and no local comments documenting numerical edge cases beyond the high-level loop-order notes.
- Risk signal: successful builds under AMD-specialized feature combinations also require the separately defined `matmul_c16_avx128_fma3` and `matmul_c16_avx128_fma4` symbols to be present at link time.
