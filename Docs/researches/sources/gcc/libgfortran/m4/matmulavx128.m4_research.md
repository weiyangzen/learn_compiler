# Research: sources/gcc/libgfortran/m4/matmulavx128.m4

## Purpose
- Emits a reduced set of AVX/FMA-specialized `MATMUL` entry points for targets where 128-bit AVX kernels are used as standalone generated objects.

## Important APIs/Data Structures
- Defines `matmul_name` and `blas_call`, then emits `__target__("avx,fma")` and `__target__("avx,fma4")` functions.
- Includes `matmul_internal.m4` for the actual computation body.
- Uses `internal_proto` to expose the specialized helpers inside libgfortran.

## Control Flow
- There is no dispatch wrapper here; the file directly defines specialized implementations and reuses the shared internal kernel.
- Each emitted function has the full `matmul` signature including BLAS controls.

## Dependencies
- Depends on `iparm.m4`, `matmul_internal.m4`, and compiler support for the target attributes.
- Shares the same descriptor/runtime dependencies as the main `matmul` template.

## Integration Points
- Likely feeds separate generated objects such as `generated/matmulavx128_*.c` that complement the main dispatcher-based `matmul` files.
- Reuses the exact internal kernel contract from `matmul_internal.m4`.

## Risks
- Specialized-only files can drift from the main dispatcher template if signatures or calling conventions change in one place but not the other.
- Compiler or assembler support for `fma4` is less universal, so this path is particularly configuration-sensitive.

## Test/Build Signals
- Build-time compilation of the target-attributed functions is the main signal that the target toolchain supports these generated variants.
- Semantic testing should match these helpers against the generic `matmul` implementation on the same shapes.
