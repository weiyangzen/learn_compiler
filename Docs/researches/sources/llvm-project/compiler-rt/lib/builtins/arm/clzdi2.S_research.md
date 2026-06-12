# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/clzdi2.S

**Purpose:** Implements count-leading-zeros for 64-bit ARM values.
**Important APIs/data structures:** Exports `__clzdi2`; uses `r0:r1` input with endian-specific high-half selection.
**Control flow:** If hardware `clz` is available, checks the high half and adds 32 when it must count in the low half. Otherwise, performs a binary-search shift sequence over the selected nonzero half.
**Dependencies:** Includes `../assembly.h`; uses `__ARM_FEATURE_CLZ` and `__ARMEB__`.
**Integration points:** Used by compiler builtins and by other soft-float routines needing normalization.
**Risks:** The fallback assumes the full input is nonzero, matching libgcc helper expectations.
**Test/build signals:** Test high-half zero/nonzero cases and endian variants.
