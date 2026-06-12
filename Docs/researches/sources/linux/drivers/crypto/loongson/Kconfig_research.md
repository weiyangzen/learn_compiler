# Research: sources/linux/drivers/crypto/loongson/Kconfig

## Purpose
This Kconfig file exposes the Loongson RNG crypto driver as a selectable tristate option.

## Important APIs / Data Structures
- `config CRYPTO_DEV_LOONGSON_RNG` defines the option.
- `depends on MFD_LOONGSON_SE` ties the driver to the Loongson security-engine MFD support.

## Control Flow
During configuration, enabling the symbol permits the RNG driver to be built either built-in or as a module, but only when the Loongson SE parent support is available.

## Dependencies
- Kconfig infrastructure.
- `MFD_LOONGSON_SE` parent-driver symbol.

## Integration Points
- Feeds the corresponding `Makefile` so `loongson-rng.o` is compiled.

## Risks
- Missing the MFD dependency would allow a child driver build with no parent engine support.

## Test / Build Signals
- The key signal is that `CRYPTO_DEV_LOONGSON_RNG` appears only when `MFD_LOONGSON_SE` is enabled.
