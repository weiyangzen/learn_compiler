# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/bswapsi2.S

**Purpose:** Implements 32-bit byte swap for ARM.
**Important APIs/data structures:** Exports `__bswapsi2`; input and output use `r0`.
**Control flow:** ARMv6+ uses `rev`; older ARM computes byte reversal with rotate/xor/mask operations.
**Dependencies:** Includes `../assembly.h`; depends on `__ARM_ARCH`.
**Integration points:** Runtime helper for compiler byte-swap builtins and lowering.
**Risks:** Pre-v6 fallback has more instruction-level opportunities for masking mistakes.
**Test/build signals:** Known-value byte-swap tests on architectures with and without `rev`.
