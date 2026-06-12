# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/comparesf2.S

**Purpose:** Implements several single-precision soft-float comparison routines directly in assembly.
**Important APIs/data structures:** Exports `__eqsf2` with aliases `__lesf2`, `__ltsf2`, `__nesf2`, exports `__gtsf2` with alias `__gesf2`, and exports `__unordsf2` plus `__aeabi_fcmpun`.
**Control flow:** Macro `COMPARESF2_FUNCTION_BODY` computes ordering from sign-stripped bit patterns, handles signed zeros, then applies a caller-provided NaN policy. `__unordsf2` only tests for NaN.
**Dependencies:** Includes `../assembly.h`; handles hard-float argument moves and Thumb1 constraints.
**Integration points:** Provides libgcc-compatible single compare symbols and ARM EABI unordered predicate.
**Risks:** `__eqsf2` and `__gtsf2` intentionally differ only in NaN return value; aliasing must stay aligned with libgcc semantics.
**Test/build signals:** Test all compare symbols with less/equal/greater/unordered values in Thumb1 and non-Thumb1 builds.
