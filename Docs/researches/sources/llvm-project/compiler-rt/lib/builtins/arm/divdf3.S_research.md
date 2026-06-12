# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/divdf3.S

**Purpose:** Implements ARM/Thumb2 double-precision software division.
**Important APIs/data structures:** Exports `__divdf3` and `__aeabi_ddiv`; uses register aliases from `crt_endian.h`, reciprocal lookup table, and multiword multiply temporaries.
**Control flow:** Classifies NaN, infinity, zero, and denormal cases; normalizes mantissas; estimates reciprocal of the divisor with Newton-Raphson iterations; multiplies by the numerator; then rounds or enters correction logic near boundaries.
**Dependencies:** Includes `../assembly.h` and `crt_endian.h`; uses DSP multiply variants when available.
**Integration points:** ARM EABI and libgcc-compatible helper for double division without hardware support.
**Risks:** Approximation error bounds and correction path are mathematically delicate; comments cite external formal proof.
**Test/build signals:** Requires extensive IEEE division tests, especially rounding-boundary cases, denormals, infinities, NaNs, and zero division.
