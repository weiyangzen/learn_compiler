# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/dcmp.h

**Purpose:** Provides shared in-function assembly logic for double-precision comparisons.
**Important APIs/data structures:** Expects including files to define operand aliases, `SetReturnRegister`, `SetReturnRegisterNE`, and `LOCAL_LABEL(NaN)`.
**Control flow:** Splits positive and negative cases, performs fast no-NaN comparisons, handles signed zero equality, detects infinities versus NaNs, and branches to the including file's NaN handler.
**Dependencies:** Included from `.S` files inside function definitions; relies on ARM condition flags and register aliases.
**Integration points:** Used by `cmpdf2.S` and related double comparison functions to avoid duplicating complex compare logic.
**Risks:** Macro contract is implicit; including files must supply compatible labels and return-value macros.
**Test/build signals:** All consumers need NaN, infinity, signed-zero, and sign-order comparison tests.
