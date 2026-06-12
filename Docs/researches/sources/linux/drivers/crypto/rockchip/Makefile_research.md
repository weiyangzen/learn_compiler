# Research: sources/linux/drivers/crypto/rockchip/Makefile

## Purpose
Defines the Rockchip crypto driver object composition for Kbuild.

## Important APIs/Data Structures
- Build rules:
  - `obj-$(CONFIG_CRYPTO_DEV_ROCKCHIP) += rk_crypto.o`
  - `rk_crypto-objs := rk3288_crypto.o rk3288_crypto_skcipher.o rk3288_crypto_ahash.o`

## Control Flow
- Enabling `CONFIG_CRYPTO_DEV_ROCKCHIP` links the shared probe/core file plus separate skcipher and ahash implementation objects into one `rk_crypto.o` module.

## Dependencies
- Depends on Kconfig symbol `CONFIG_CRYPTO_DEV_ROCKCHIP`.
- Implies skcipher support lives in `rk3288_crypto_skcipher.o` even though that source file was not part of this work item.

## Integration Points
- Mirrors the runtime registration in `rk3288_crypto.c`, which pulls algorithm descriptors defined across the linked object files.

## Risks
- Because the module is multi-object, missing any one object would leave extern algorithm descriptors unresolved.
- The inclusion of `rk3288_crypto_skcipher.o` is a build-time dependency outside the subset of files requested here.

## Test/Build Signals
- Build signal is whether `rk_crypto.o` links successfully with all three object files.
- Configuration testing mainly needs to confirm the aggregate module is produced when the Kconfig symbol is enabled.
