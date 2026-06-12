# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/bswapdi2.S

**Purpose:** Implements 64-bit byte swap for ARM.
**Important APIs/data structures:** Exports `__bswapdi2`; input and output use `r0:r1`.
**Control flow:** ARMv6+ uses `rev` on both 32-bit halves and swaps their positions. Older ARM synthesizes byte reversal with rotates, xor, bic, and shifts.
**Dependencies:** Includes `../assembly.h`; branches on `__ARM_ARCH`.
**Integration points:** Supports compiler-emitted byte-swap helper calls on ARM.
**Risks:** Half ordering must be reversed as well as bytes within each half.
**Test/build signals:** Test patterns such as `0x0123456789abcdef` across pre-v6 and v6+ builds.
