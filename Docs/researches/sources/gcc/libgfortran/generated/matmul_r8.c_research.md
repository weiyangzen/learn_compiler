# Research: sources/gcc/libgfortran/generated/matmul_r8.c

## Purpose
This generated libgfortran runtime source implements the Fortran `MATMUL` intrinsic for `REAL(8)` operands and results. It is the public entry point for double-precision matrix multiplication, handling rank-1/rank-2 descriptor normalization, optional BLAS offload, and CPU-specific dispatch across multiple specialized kernels.

## Important APIs/data structures
- `matmul_r8(...)`: exported runtime entry point used by libgfortran callers.
- `matmul_r8_vanilla(...)`: generic fallback implementation when no preferred CPU kernel is selected.
- `matmul_r8_avx(...)`, `matmul_r8_avx2(...)`, `matmul_r8_avx512f(...)`: Intel-oriented specialized kernels behind target attributes.
- `matmul_r8_avx128_fma3(...)`, `matmul_r8_avx128_fma4(...)`: AMD-oriented AVX128 kernels.
- `gfc_array_r8`: Fortran descriptor carrying base address, rank, extents, strides, and offset.
- Descriptor macros from `libgfortran.h`: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DIMENSION_SET`.
- Allocation/runtime helpers: `xmallocarray`, `size0`, `runtime_error`, `compile_options.bounds_check`.
- `blas_call`: function-pointer type for front-end supplied GEMM interop.

## Control flow
The exported `matmul_r8` uses a static cached function pointer and `__atomic_load_n`/`__atomic_store_n` to select a kernel once per process. Intel CPUs prefer `avx512f`, then `avx2+fma`, then `avx`; AMD CPUs prefer the AVX128 FMA3 or FMA4 variants; otherwise the code falls back to `matmul_r8_vanilla`.

Each kernel follows the same runtime structure. It asserts that at least one operand is rank 2, allocates the result descriptor when `retarray->base_addr` is null, and performs descriptor bounds validation when runtime bounds checking is enabled. Rank-1 operands are reinterpreted as row or column matrices by adjusting extents and synthetic strides.

After shape setup, the code first attempts BLAS offload when `try_blas` is enabled, the operand/result layouts are contiguous enough, and the operation size exceeds `blas_limit^3`. If BLAS is skipped, the kernel chooses among several inlined execution paths:
- a tuned blocked kernel for `rxstride == 1 && axstride == 1 && bxstride == 1 && rank(b) != 1`
- transpose-friendly dot-product paths when `aystride == 1 && bxstride == 1`
- a vector-matrix path when `rank(a) == 1`
- a zero-and-accumulate triple loop when `axstride < aystride`
- a final scalar fallback with explicit inner products

The tuned kernel allocates a temporary packing buffer `t1`, tiles work in 256-element panels, unrolls output blocks up to `4x4`, and frees `t1` before returning.

## Dependencies
- `libgfortran.h` for descriptor definitions, runtime helpers, and type aliases.
- `<string.h>` and `<assert.h>`.
- Compiler builtins: `__builtin_cpu_is`, `__builtin_cpu_supports`, and atomic builtins for one-time dispatch caching.
- Build-time feature macros such as `HAVE_GFC_REAL_8`, `HAVE_AVX`, `HAVE_AVX2`, `HAVE_AVX512F`, `HAVE_FMA3`, `HAVE_FMA4`, and `HAVE_AVX128`.

## Integration points
- Called by generated/front-end Fortran code whenever `REAL(8)` `MATMUL` is lowered to libgfortran runtime support.
- Accepts an optional BLAS `gemm` callback from the front end, making this file the bridge between generic runtime semantics and external high-performance GEMM implementations.
- Depends on descriptor conventions shared across libgfortran array intrinsics, so shape/stride semantics must stay aligned with the rest of the runtime.
- CPU dispatch policy here affects global runtime behavior for `REAL(8)` MATMUL on supported Intel and AMD machines.

## Risks
- The file is generated and highly duplicated, so hand edits risk divergence from the generator and from sibling typed kernels.
- CPU vendor detection is coarse: dispatch differs for Intel versus AMD, which could miss optimal paths on other vendors or future microarchitectures.
- The blocked kernel uses raw `malloc` for `t1` without an explicit null check in this source, so failure handling relies on platform/runtime behavior outside this function.
- Correctness depends on delicate stride/rank reinterpretation for vector-matrix and transpose-temporary cases; off-by-one or descriptor mismatches would surface as runtime errors or silent miscomputations.
- BLAS handoff assumes compatible leading dimensions and transpose flags derived from descriptor strides; unusual non-contiguous layouts are intentionally filtered out.

## Test/build signals
- Compiled only when `HAVE_GFC_REAL_8` is enabled.
- Additional kernels are conditionally built behind AVX/FMA feature macros, so build configuration materially changes the code that exists in the object file.
- Presence of both public dispatch and `internal_proto` specialized entries indicates this source is meant to participate in multi-version runtime builds.
- Runtime signals include bounds-check failures via `runtime_error`, successful BLAS delegation on large contiguous problems, and architecture-dependent kernel selection cached after first call.
