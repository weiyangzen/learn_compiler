# Research: sources/linux/drivers/crypto/ti/Kconfig

## Purpose
Declares the kernel configuration option for the TI DTHE V2 cryptography engine driver and the crypto framework features it requires.

## Important APIs/Data Structures
- `config CRYPTO_DEV_TI_DTHEV2`: tristate option enabling the TI K3 DTHE V2 hardware crypto driver.
- Dependency and select clauses:
  `depends on ARCH_K3 || COMPILE_TEST`
  `select CRYPTO_ENGINE`
  `select CRYPTO_SKCIPHER`
  `select CRYPTO_ECB`
  `select CRYPTO_CBC`
  `select CRYPTO_CTR`
  `select CRYPTO_XTS`
  `select CRYPTO_GCM`
  `select CRYPTO_CCM`
  `select SG_SPLIT`

## Control Flow
- Kconfig evaluates this entry during configuration.
- On TI K3 platforms or compile-test builds, users may enable the symbol as built-in or module.
- Selecting it automatically enables the crypto engine framework and the cipher/mode support expected by the implementation file linked from the matching Makefile.

## Dependencies
- Kconfig core.
- Architecture symbol `ARCH_K3` and generic `COMPILE_TEST`.
- The downstream build target `dthev2.o` referenced from `sources/linux/drivers/crypto/ti/Makefile`.

## Integration Points
- Controls whether the TI DTHE V2 driver is even compiled.
- Documents, through `select`, that the driver integrates with the generic crypto engine infrastructure and implements multiple AES modes including AEAD modes.

## Risks
- `select` chains make this option pull in several crypto primitives automatically; a careless rename or removal can break the build graph outside the TI directory.
- The help text promises side-channel-resistant hardware offload, so exposing the option on unsupported platforms would be misleading.

## Test/Build Signals
- The main signals are Kconfig visibility on K3 or `COMPILE_TEST`, successful dependency resolution, and subsequent compilation/linking of the TI driver objects.
