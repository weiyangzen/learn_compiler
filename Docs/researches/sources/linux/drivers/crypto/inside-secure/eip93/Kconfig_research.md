# Research: sources/linux/drivers/crypto/inside-secure/eip93/Kconfig

## Purpose
This Kconfig entry exposes the build-time option for the Inside Secure EIP93 crypto accelerator driver and documents the algorithm classes that the driver is intended to offload.

## Important APIs/Data Structures
- `config CRYPTO_DEV_EIP93` is the controlling tristate option.
- `depends on SOC_MT7621 || ARCH_AIROHA || ECONET || COMPILE_TEST` constrains normal enablement to specific platforms, while still allowing build coverage through `COMPILE_TEST`.
- `select` lines pull in crypto library and API dependencies: AES, DES, skcipher, AEAD, authenc, MD5, SHA1, and SHA256.
- The help text states the intended algorithm coverage: AES ECB/CBC/CTR, DES/3DES ECB/CBC, and authenc AEAD combinations when the IP supports them.

## Control Flow
- There is no runtime control flow. Build-time control flow is: if the symbol is enabled, Kbuild may build the EIP93 driver module or built-in object; if disabled, the subdirectory contributes no EIP93 runtime code.

## Dependencies
- Depends on platform gating symbols and on the selected crypto helper/config symbols.
- Works together with `inside-secure/eip93/Makefile`, which uses `CONFIG_CRYPTO_DEV_EIP93` to emit the final object.

## Integration Points
- Integrates with menuconfig to expose the user-facing option and required crypto framework dependencies.
- Acts as the policy layer for the object list declared in `inside-secure/eip93/Makefile`.

## Risks
- The dependency expression is platform-specific. If a new supported SoC is added without updating this file, the driver may remain unavailable outside `COMPILE_TEST`.
- `select` can force-enable prerequisite crypto symbols; if the implementation stops supporting one of those algorithm classes, the Kconfig contract would become misleading.

## Test/Build Signals
- Configuration success is visible when `CRYPTO_DEV_EIP93` can be enabled on supported platforms or via `COMPILE_TEST`.
- Build coverage signal: `COMPILE_TEST` explicitly allows compile-only verification on unsupported hardware platforms.
- The help text is also a behavior contract; test planning should include the enumerated cipher and AEAD classes.

