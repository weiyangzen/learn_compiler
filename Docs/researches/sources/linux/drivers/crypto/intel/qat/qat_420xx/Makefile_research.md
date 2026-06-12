# Research: sources/linux/drivers/crypto/intel/qat/qat_420xx/Makefile

## Purpose
This Makefile defines the build recipe for the QAT `420xx` family. It creates one composite object from the generic family driver entrypoint and the `420xx` hardware-data description file.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_QAT_420XX) += qat_420xx.o` declares the family object.
- `qat_420xx-y := adf_drv.o adf_420xx_hw_data.o` shows the split between generic family driver logic (`adf_drv.o`) and the platform-description layer in this subset (`adf_420xx_hw_data.o`).

## Control Flow
- When `CONFIG_CRYPTO_DEV_QAT_420XX` is enabled, Kbuild compiles both component objects and links them into `qat_420xx.o`.
- Disabling the symbol removes the entire family from the build.

## Dependencies
- Depends on the `CRYPTO_DEV_QAT_420XX` Kconfig symbol and, transitively, on the shared QAT common include path set by the parent Makefile.

## Integration Points
- The composite object boundary makes `adf_420xx_hw_data.c` the hardware-description provider consumed by the generic `adf_drv.o` logic.
- Any new family-specific source file would need to be added here to become part of the driver.

## Risks
- Because the family depends on a generic driver plus a hardware-data file, mismatches between function-pointer expectations and the hardware-data initializer are a common integration hazard.

## Test/Build Signals
- The expected build artifact is `qat_420xx.o`.
- Link success confirms that `adf_420xx_hw_data.c` provides the initialization symbols referenced by the generic driver layer.
