# Research: sources/linux/arch/riscv/crypto/Kconfig

## Purpose
This Kconfig menu exposes the RISC-V accelerated crypto algorithms implemented in `arch/riscv/crypto/`.

## Important APIs/data structures
It defines `CRYPTO_AES_RISCV64` and `CRYPTO_SM4_RISCV64`. Both require 64-bit builds, vector-crypto toolchain support, and efficient vector unaligned access. The AES option selects `CRYPTO_LIB_AES` and `CRYPTO_SKCIPHER`; the SM4 option selects `CRYPTO_ALGAPI` and `CRYPTO_SM4`.

## Control flow
Kconfig gating ensures the crypto objects are only visible when both the toolchain and the architecture configuration can support the vector-crypto instructions used by the implementation files.

## Dependencies
It depends on architecture-level toolchain capability symbols such as `TOOLCHAIN_HAS_VECTOR_CRYPTO` and `RISCV_EFFICIENT_VECTOR_UNALIGNED_ACCESS`, plus the generic crypto subsystem Kconfig symbols it selects.

## Integration points
The sibling `Makefile` consumes these symbols to include the AES and SM4 objects. The module init paths in the glue files rely on this menu to keep unsupported builds from compiling the code at all.

## Risks
The dependency chain is important: if the toolchain gates are wrong, the build may attempt to assemble unsupported vector-crypto instructions. The unaligned-access dependency also reflects a performance and correctness assumption embedded in the glue code.

## Test/build signals
Useful signals are correct menu visibility, successful compilation when the required extensions are enabled, and absence of these modules in unsupported configurations.
