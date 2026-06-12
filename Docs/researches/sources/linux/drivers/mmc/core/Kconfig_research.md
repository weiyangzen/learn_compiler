# Research: sources/linux/drivers/mmc/core/Kconfig

## Purpose
Defines feature-level configuration for the MMC core: power sequencing helpers, the block device driver, per-device minor allocation, SDIO UART support, host testing, and inline crypto support.

## Important APIs/Data Structures
- `PWRSEQ_EMMC`, `PWRSEQ_SD8787`, and `PWRSEQ_SIMPLE` enable hardware reset/power-sequence helpers for OF-described devices.
- `MMC_BLOCK` enables the block-device driver and implies BFQ.
- `MMC_BLOCK_MINORS` controls per-card minor allocation from the MMC block major.
- `SDIO_UART` enables the SDIO UART/GPS function driver.
- `MMC_TEST` enables the debugfs-driven host test driver.
- `MMC_CRYPTO` enables inline crypto engine support when block inline encryption is available.

## Control Flow
These symbols are visible only after the top-level `MMC` menu is enabled. Their values feed `core/Makefile`, where selected helpers and drivers become objects or modules. `MMC_BLOCK_MINORS` is only available when `MMC_BLOCK` is enabled and provides the compile-time default for the `mmcblk.perdev_minors` module parameter.

## Dependencies
Depends on Kconfig symbols such as `OF`, `BLOCK`, `RPMB`, `TTY`, `BLK_INLINE_ENCRYPTION`, and selected wireless/Bluetooth/SDIO symbols for SD8787 power sequencing.

## Integration Points
The block driver consumes `CONFIG_MMC_BLOCK` and `CONFIG_MMC_BLOCK_MINORS`; crypto support adds `crypto.o` to `mmc_core`; pwrseq symbols add helper modules used by host/card initialization; `MMC_TEST` and `SDIO_UART` add optional function drivers.

## Risks
Defaults enable common power-sequence helpers and the block driver, so dependency mistakes can affect broad builds. The `MMC_BLOCK` dependency `RPMB || !RPMB` deliberately allows either RPMB state and should not be simplified without understanding tristate interactions. `MMC_TEST` can overwrite card contents at runtime.

## Test/Build Signals
Changing each symbol should map directly to the objects listed in `core/Makefile`. `CONFIG_MMC_BLOCK=m` should produce `mmc_block.ko`; `CONFIG_MMC_CRYPTO=y` should compile `crypto.o` into `mmc_core`; `MMC_BLOCK_MINORS` should appear as the default `perdev_minors` value.
