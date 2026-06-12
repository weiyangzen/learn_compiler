# Research: sources/linux/drivers/crypto/marvell/Kconfig

## Purpose
This Kconfig file defines the Marvell crypto driver menu entries and the dependency graph for CESA and Octeon CPT drivers.

## Important APIs / Data Structures
- `config CRYPTO_DEV_MARVELL` is the common umbrella symbol selected by Marvell crypto drivers.
- `config CRYPTO_DEV_MARVELL_CESA` defines the CESA driver option and selects AES/DES libs, `CRYPTO_SKCIPHER`, `CRYPTO_HASH`, and `SRAM`.
- Additional Octeon CPT options share the Marvell umbrella but are outside this work item’s implementation files.

## Control Flow
During configuration, selecting the CESA option pulls in the generic crypto framework pieces and SRAM support required by the Marvell engine driver. Platform dependencies restrict visibility to Orion/MVEBU or `COMPILE_TEST`.

## Dependencies
- Kconfig and architecture symbols like `PLAT_ORION` and `ARCH_MVEBU`.
- Selected crypto framework library symbols.

## Integration Points
- Drives the top-level Marvell `Makefile`, which in turn descends into `cesa/`.

## Risks
- Incorrect selects or dependencies would either hide valid builds or allow incomplete ones lacking required crypto primitives or SRAM support.

## Test / Build Signals
- The CESA symbol should only be available on supported platforms or under compile test.
- Enabling it should automatically select the support libraries named in this file.
