# Research: sources/linux/include/linux/platform_data/hsmmc-omap.h

## Purpose
This header defines platform data and hardware flags for OMAP high-speed MMC controllers. It captures voltage capabilities, errata, register offsets, bus capabilities, PM capabilities, nonremovable-card behavior, and variant identity.

## Important APIs/data structures
- Dev-attr flags include `OMAP_HSMMC_SUPPORTS_DUAL_VOLT`, `OMAP_HSMMC_BROKEN_MULTIBLOCK_READ`, and `OMAP_HSMMC_SWAKEUP_MISSING`.
- `struct omap_hsmmc_dev_attr` stores those hardware flags.
- `struct omap_hsmmc_platform_data` contains a device back-link, maximum bus frequency, controller flags, register offset, host caps, PM caps, nonremovable and regulator-off behavior bits, feature bits such as `HSMMC_HAS_PBIAS`, `HSMMC_HAS_UPDATED_RESET`, and `HSMMC_HAS_HSPE_SUPPORT`, plus version/name/OCR mask fields.

## Control flow
Platform setup supplies controller attributes before the MMC host probes. The driver reads voltage/errata/feature fields, adjusts host capabilities and register access, avoids broken operations, and configures power/reset behavior for removable or embedded cards.

## Dependencies
The header relies on Linux bit helpers/types and forward-declares `struct mmc_card`; it also references `struct device` through the pdata.

## Integration points
OMAP platform setup, MMC host driver, voltage regulator/PBIAS handling, PM wake behavior, and card-detection policy integrate through this pdata.

## Risks
Wrong errata flags can enable unsafe multiblock reads or miss wakeup workarounds. `ocr_mask`, caps, and dual-voltage flags must match board wiring. Nonremovable and regulator-off flags affect eMMC power sequencing.

## Test/build signals
Build signals include OMAP MMC driver compilation with feature bits. Runtime validation should cover card detection, voltage negotiation, multiblock reads on affected SoCs, suspend/resume wake, and eMMC power-cycle behavior.
