# Research: sources/linux/drivers/crypto/marvell/Makefile

## Purpose
This Makefile routes Marvell crypto configuration symbols to the corresponding subdirectories.

## Important APIs / Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_MARVELL_CESA) += cesa/`
- Additional rules for `octeontx/` and `octeontx2/`

## Control Flow
Kbuild conditionally descends into the `cesa/` directory when the CESA driver is enabled, and into the CPT directories when their symbols are enabled.

## Dependencies
- Linux kbuild and the Marvell crypto config symbols.

## Integration Points
- This is the direct bridge from `CRYPTO_DEV_MARVELL_CESA` to the CESA implementation files in this work item.

## Risks
- Misrouting symbols here would make Kconfig selections ineffective.

## Test / Build Signals
- The presence of the `cesa/` subtree in the build when CESA is enabled is the key signal.
