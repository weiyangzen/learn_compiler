# Research: sources/linux/drivers/crypto/allwinner/Makefile

## Purpose
Selects which Allwinner crypto engine subdirectories are built.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_SUN4I_SS) += sun4i-ss/`
- `obj-$(CONFIG_CRYPTO_DEV_SUN8I_CE) += sun8i-ce/`
- `obj-$(CONFIG_CRYPTO_DEV_SUN8I_SS) += sun8i-ss/`

## Control Flow
Build-time only. Kbuild includes the matching subdirectory based on enabled Allwinner engine symbols.

## Dependencies
Depends on the config symbols defined in `drivers/crypto/allwinner/Kconfig`.

## Integration Points
This file is the immediate handoff from vendor-level config to the engine-specific Makefiles for `sun4i-ss` and `sun8i-ce`.

## Risks
Small file, but high leverage: a one-line mistake would disconnect an engine family from the build.

## Test/Build Signals
Successful engine-object compilation under each enabled `CONFIG_CRYPTO_DEV_SUN*` option is the expected signal.
