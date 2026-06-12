# Research: sources/linux/drivers/crypto/xilinx/Makefile

## Purpose
Declares the build mapping for the Xilinx/AMD crypto accelerator drivers in this directory.

## Important APIs/data structures
- `obj-$(CONFIG_CRYPTO_DEV_XILINX_TRNG) += xilinx-trng.o`
- `obj-$(CONFIG_CRYPTO_DEV_ZYNQMP_AES) += zynqmp-aes-gcm.o`
- `obj-$(CONFIG_CRYPTO_DEV_ZYNQMP_SHA3) += zynqmp-sha.o`

## Control flow
This file only affects build composition. Enabling the respective Kconfig symbols causes the TRNG, AES-GCM, and SHA3 accelerators to be compiled as independent objects/modules. Runtime control flow then starts in the platform-driver or module-init entry points defined in each source file.

## Dependencies
- Kconfig symbols outside this file decide which objects are built.
- The three listed implementation units rely on platform, firmware, DMA, and crypto framework support.

## Integration points
- Shows that these drivers are independent peers rather than one combined module.
- Reflects the split between RNG, AEAD, and shash functionality in the Xilinx crypto stack.

## Risks
- Build-time separation means platform images can easily include one accelerator but omit another; feature expectations must track config state.
- Any shared assumptions across these objects are not enforced here because each object is built separately.

## Test/build signals
- Build signal is presence of the corresponding `.o`/module artifacts when each config symbol is enabled.
- There are no tests or runtime hooks in the Makefile itself.
