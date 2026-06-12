# Research: sources/linux/drivers/crypto/cavium/nitrox/Kconfig

## Purpose
- Defines Kconfig symbols for the Cavium Nitrox driver family and the specific CNN55XX PF driver.

## Important APIs/Data Structures
- `config CRYPTO_DEV_NITROX` is the hidden umbrella symbol that selects core crypto and firmware-loader dependencies.
- `config CRYPTO_DEV_NITROX_CNN55XX` is the user-facing tristate for the CNN55XX driver and depends on `PCI_MSI` and `64BIT`.

## Control Flow
- Build-time only: selecting the CNN55XX option selects `CRYPTO_DEV_NITROX`, which in turn activates subtree Kbuild and pulls in crypto framework prerequisites.

## Dependencies
- Selects `CRYPTO_SKCIPHER`, `CRYPTO_AES`, `CRYPTO_LIB_DES`, and `FW_LOADER`.
- The visible driver depends on PCI MSI support and a 64-bit kernel.

## Integration Points
- Feeds directly into the Nitrox subtree Makefile, which builds the `n5pf` module and optional SR-IOV/debugfs pieces.
- Encodes that firmware loading is a first-class runtime dependency for Nitrox.

## Risks
- Hidden/public symbol layering means downstream Makefiles assume the select remains intact.
- Kconfig cannot validate external firmware availability or the SR-IOV/debugfs optional feature mix.

## Test/Build Signals
- Build signal: enabling `CRYPTO_DEV_NITROX_CNN55XX` should produce the Nitrox module and pull in its crypto prerequisites.
- Dependency resolution in menuconfig is the only logic encoded here.
