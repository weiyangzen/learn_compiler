# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/clzsi2.S

**Purpose:** Implements count-leading-zeros for 32-bit ARM values.
**Important APIs/data structures:** Exports `__clzsi2`; input and result are in `r0`.
**Control flow:** Uses hardware `clz` when available. Otherwise performs staged tests at shifts 16, 8, 4, and 2, then computes the final one-bit adjustment.
**Dependencies:** Includes `../assembly.h`; uses `__ARM_FEATURE_CLZ`.
**Integration points:** Shared helper for integer builtins and soft-float normalization.
**Risks:** Fallback assumes nonzero input; callers must not expect defined `clz(0)` unless ABI specifies it elsewhere.
**Test/build signals:** Test powers of two, high-bit set values, and fallback builds without `clz`.
