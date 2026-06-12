# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/cmpsf2.S

**Purpose:** Implements libgcc-compatible single three-way comparison for ARM.
**Important APIs/data structures:** Exports `__cmpsf2`, aliases `__lesf2`, `__ltsf2`, `__eqsf2`, `__nesf2`, and internal `__compiler_rt_softfp_cmpsf2`.
**Control flow:** Hard-float wrapper moves from `s0/s1`; shared `fcmp.h` compares single-precision encodings and returns -1/0/+1, with NaN returning +1.
**Dependencies:** Includes `../assembly.h` and `fcmp.h`.
**Integration points:** Used by ARM EABI single comparison predicates and generic libgcc-compatible calls.
**Risks:** Alias grouping bakes in one unordered convention for several symbols.
**Test/build signals:** Compare finite values, signed zero equality, infinities, and NaNs.
