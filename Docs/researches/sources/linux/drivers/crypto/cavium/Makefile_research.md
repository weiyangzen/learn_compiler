# Research: sources/linux/drivers/crypto/cavium/Makefile

## Purpose
- Top-level build glue for Cavium crypto drivers under `drivers/crypto`, routing Kbuild into the `cpt/` and `nitrox/` subdirectories.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_CPT) += cpt/` enables the CPT subtree.
- `obj-$(CONFIG_CRYPTO_DEV_NITROX) += nitrox/` enables the Nitrox subtree.

## Control Flow
- Build-time only: Kbuild evaluates configuration symbols and descends into the selected subdirectories.

## Dependencies
- Depends entirely on Kconfig symbols defined in the CPT and Nitrox subtrees.

## Integration Points
- This file is the handoff from the generic crypto driver directory to Cavium-specific implementations.
- It determines whether any of the files in this work item are even compiled.

## Risks
- Mis-set config symbols can silently exclude one or both driver families from the build.
- There is no runtime safety net here; incorrect Kbuild wiring only shows up as missing objects or missing modules.

## Test/Build Signals
- Primary signal is object inclusion during kernel build.
- Successful builds should show Kbuild descending into `cpt/` and `nitrox/` when the corresponding symbols are enabled.
