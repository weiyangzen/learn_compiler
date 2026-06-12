# Research: sources/gcc/libgfortran/generated/matmul_i1.c

## Purpose
This generated libgfortran runtime source implements the Fortran `MATMUL` intrinsic for unsigned 1-byte integer arrays (`GFC_UINTEGER_1`, descriptor type `gfc_array_m1`). It supports matrix-matrix, vector-matrix, and matrix-vector cases by treating rank-1 operands as implicit row or column matrices. The file contains both generic scalar code and architecture-specialized entry points so the runtime can pick faster kernels on supported x86 CPUs.

## Important APIs and Data Structures
- `void matmul_i1(gfc_array_m1 *retarray, gfc_array_m1 *a, gfc_array_m1 *b, int try_blas, int blas_limit, blas_call gemm)`: exported runtime entry point used by generated Fortran code.
- `typedef void (*blas_call)(...)`: front-end-supplied BLAS `gemm` callback signature specialized for `GFC_UINTEGER_1`.
- `gfc_array_m1`: libgfortran array descriptor carrying `base_addr`, dimensions, strides, extent, and offset metadata.
- Descriptor macros from `libgfortran.h`: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DIMENSION_SET`.
- Runtime helpers: `xmallocarray`, `size0`, `runtime_error`, `compile_options.bounds_check`.
- CPU dispatch state: a static cached function pointer `matmul_p` loaded/stored with `__atomic_load_n` and `__atomic_store_n`.
- Specialized kernels:
  - `matmul_i1_avx`
  - `matmul_i1_avx2`
  - `matmul_i1_avx512f`
  - AMD-targeted declarations `matmul_i1_avx128_fma3` and `matmul_i1_avx128_fma4`
  - Fallback `matmul_i1_vanilla`

## Control Flow
1. The public entry point `matmul_i1` lazily selects a kernel based on CPU vendor and ISA support, then caches the selected function pointer for future calls.
2. Each kernel begins by validating operand rank assumptions with `assert(GFC_DESCRIPTOR_RANK(a) == 2 || GFC_DESCRIPTOR_RANK(b) == 2)`.
3. If `retarray->base_addr == NULL`, the code infers result dimensions from operand ranks/extents, updates the descriptor with `GFC_DIMENSION_SET`, allocates storage with `xmallocarray`, and resets `offset` to zero.
4. If the destination is preallocated and bounds checking is enabled, the function compares expected and actual result extents and raises `runtime_error` on mismatch.
5. The code normalizes stride/count variables:
   - rank-1 result uses one stride for both axes
   - rank-1 `a` is treated as `[1, count]`
   - rank-1 `b` is treated as `[count, 1]`
6. It validates the shared inner dimension by comparing `count` against `GFC_DESCRIPTOR_EXTENT(b, 0)` and errors on mismatch.
7. Execution then chooses among multiplication strategies:
   - BLAS path when `try_blas` is set, the storage layout is compatible, dimensions exceed `POW3(blas_limit)`, and leading dimensions are positive.
   - A blocked contiguous kernel when result, `a`, and `b` all have unit x-stride and `b` is rank 2.
   - Simpler scalar fast paths for contiguous transpose-like layouts.
   - Generic scalar loops with two loop orderings:
     - zero destination then accumulate when `axstride < aystride`
     - compute one scalar accumulator per output element otherwise
8. The blocked kernel allocates a temporary packed buffer `t1`, uses tiled loops (`jj` by 512, `ll` by 256, `ii` by 256), performs partial unrolling, then frees `t1`.

## Dependencies
- `libgfortran.h` for descriptor types/macros, runtime helpers, compile options, and symbol-export macros.
- Standard headers:
  - `<string.h>` appears included but is not central to the visible logic.
  - `<assert.h>` for rank and BLAS callback assertions.
- GCC/x86 builtins:
  - `__builtin_cpu_is`
  - `__builtin_cpu_supports`
  - `__attribute__((__target__(...)))`
  - atomic builtins for dispatch pointer caching
- Optional compile-time feature macros:
  - `HAVE_GFC_UINTEGER_1`
  - `HAVE_AVX`, `HAVE_AVX2`, `HAVE_AVX512F`
  - `HAVE_FMA3`, `HAVE_FMA4`, `HAVE_AVX128`

## Integration Points
- Called from GNU Fortran generated code whenever `MATMUL` is instantiated for 1-byte unsigned integer operands.
- Can delegate large compatible multiplies to a BLAS `gemm` implementation supplied by the front end through the `gemm` callback.
- Shares a generator-produced structure with other `matmul_*` files; the file is a type-specialized instance rather than hand-written standalone logic.
- Uses libgfortran descriptor conventions, so correctness depends on callers passing descriptors with valid rank, extent, stride, and base-address metadata.

## Risks
- Arithmetic is performed in `GFC_UINTEGER_1`, so accumulation wraps modulo 256; this is semantically intentional for the type but easy to misread as a precision bug.
- The blocked kernel uses raw `malloc` for `t1` and does not visibly check for allocation failure in this file.
- BLAS dispatch depends on layout/threshold heuristics and a callback whose semantics must match this integer specialization; an incompatible `gemm` target would miscompute results.
- CPU dispatch is x86-vendor specific (`intel`/`amd`) and falls back to vanilla elsewhere; performance portability is limited even when non-x86 builds compile.
- Generated duplication across ISA-specific functions increases maintenance risk if the generator emits a bug; the same defect would be replicated in multiple kernels.
- The code relies heavily on descriptor strides and rank normalization, so malformed descriptors from upstream runtime/compiler code can produce incorrect addressing.

## Test/Build Signals
- The file is compiled only when `HAVE_GFC_UINTEGER_1` is defined, which is the primary build signal that the target/runtime supports this integer kind.
- ISA-specialized bodies are gated by `HAVE_AVX`, `HAVE_AVX2`, and `HAVE_AVX512F`; the public symbol still exists through the vanilla path when those are absent.
- Presence of explicit `runtime_error` checks signals expected negative-test coverage around result shape mismatches and inner-dimension mismatches.
- Distinct fast paths for rank-1 operands, contiguous matrices, transposed-temporary layouts, BLAS routing, and CPU-specific dispatch indicate the most relevant functional/performance test axes.
- The public entry point caches the selected kernel, so repeat-call behavior and first-call dispatch behavior are both meaningful runtime signals.
