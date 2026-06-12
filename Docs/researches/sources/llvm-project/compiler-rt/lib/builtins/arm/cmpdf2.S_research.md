# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/cmpdf2.S

**Purpose:** Implements libgcc-compatible double three-way comparison for ARM.
**Important APIs/data structures:** Exports `__cmpdf2`, aliases `__ledf2`, `__ltdf2`, `__eqdf2`, `__nedf2`, and internal `__compiler_rt_softfp_cmpdf2`.
**Control flow:** VFP ABI wrapper moves arguments from `d0/d1` to GPRs, then shared `dcmp.h` logic compares bit patterns, handles signed zeros and NaNs, and returns -1/0/+1 with unordered as +1.
**Dependencies:** Includes `../assembly.h`, `crt_endian.h`, and `dcmp.h`.
**Integration points:** Base comparison routine for ARM double predicates and EABI wrappers.
**Risks:** Multiple aliases share unordered semantics, which may not match greater-than style helpers.
**Test/build signals:** Test signed zero, opposite signs, infinities, and NaN unordered return.
