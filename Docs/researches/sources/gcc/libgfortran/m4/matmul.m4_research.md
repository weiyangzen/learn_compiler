# Research: sources/gcc/libgfortran/m4/matmul.m4

## Purpose
- Generates typed implementations of the `MATMUL` intrinsic, including CPU-dispatched optimized variants and a vanilla fallback.

## Important APIs/Data Structures
- Defines `blas_call`, `matmul_name`, and `target_attribute` and includes `matmul_internal.m4` to share the actual kernel body.
- Exports `matmul_<rtype_code>` and may emit AVX, AVX2/FMA, AVX512F, or FMA4-specialized helpers depending on target macros.
- Uses runtime CPU feature checks and a cached function pointer `matmul_p` to select an implementation once.

## Control Flow
- The top-level wrapper lazily chooses the best available implementation by inspecting processor features in descending preference order.
- Specialized variants are emitted as separate functions with `__target__` attributes and identical signatures.
- If no specialization is available, the file emits a plain function that directly includes the shared kernel body.

## Dependencies
- Depends on `iparm.m4`, `matmul_internal.m4`, `libgfortran.h`, `string.h`, and `assert.h`.
- Integrates with optional BLAS entry points through the `gemm` function pointer.

## Integration Points
- `regenerate.sh` expands this template into `generated/matmul_*.c` sources for each supported type.
- Runtime CPU dispatch makes this file a bridge between portable descriptor-based semantics and target-specific vectorized kernels.

## Risks
- Dispatch logic and `__target__` attributes are target-sensitive; a mismatch with compiler support would fail at build time.
- The cached function pointer must remain safe under multithreaded first-use patterns and changing CPU feature probes.
- Because the same shared kernel body is included into multiple variants, any bug in `matmul_internal.m4` is replicated broadly.

## Test/Build Signals
- The presence of both CPU-dispatched and plain fallback paths suggests tests should cover semantic equivalence across variants.
- Build success depends on compiler support for the used target attributes and any target macros gating specialized emission.
