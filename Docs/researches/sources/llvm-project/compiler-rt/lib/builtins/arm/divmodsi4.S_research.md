# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/divmodsi4.S

**Purpose:** Implements signed 32-bit divmod by combining signed division and remainder calculation.
**Important APIs/data structures:** Exports `__divmodsi4`; takes numerator, denominator, and remainder pointer.
**Control flow:** Establishes a small frame, saves numerator and remainder pointer, calls `__divsi3` for quotient, multiplies quotient by denominator, subtracts from numerator to get remainder, stores through the pointer, and returns quotient.
**Dependencies:** Includes `../assembly.h`; depends on `__divsi3`.
**Integration points:** Backend for `__aeabi_idivmod` and generic signed divmod calls.
**Risks:** Remainder sign follows the lower division helper; stack/frame macros must preserve return state across ARM modes.
**Test/build signals:** Test quotient and stored remainder for positive and negative operand combinations.
