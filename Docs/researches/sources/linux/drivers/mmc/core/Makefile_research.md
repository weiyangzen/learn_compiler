# Research: sources/linux/drivers/mmc/core/Makefile

## Purpose
Defines how MMC core source files are linked into `mmc_core`, `mmc_block`, and optional helper/test/function modules.

## Important APIs/Data Structures
- `obj-$(CONFIG_MMC) += mmc_core.o` is the main core object.
- `mmc_core-y` includes core request handling, bus, host class, MMC/SD/SDIO protocol files, UHS-II support, slot GPIO, and regulator support.
- Conditional additions include `pwrseq.o`, `debugfs.o`, and `crypto.o`.
- `mmc_block-objs := block.o queue.o` combines block and queue handling under `CONFIG_MMC_BLOCK`.

## Control Flow
kbuild builds `mmc_core.o` whenever MMC is enabled, always linking the common protocol and bus sources. Optional config symbols append feature-specific objects. Separate `obj-*` lines build pwrseq helpers, the block driver, the test driver, and SDIO UART support as built-in or modules according to their individual tristates.

## Dependencies
Consumes symbols from `drivers/mmc/core/Kconfig` plus `CONFIG_OF` and `CONFIG_DEBUG_FS`. The listed C files depend on public MMC headers, block layer, PM, regulator, GPIO, and SDIO subsystems as applicable.

## Integration Points
This Makefile creates the binary boundaries used by the rest of the kernel: host drivers link against `mmc_core`, storage users see `mmc_block`, and optional modules register power sequencing or function-driver behavior.

## Risks
Object grouping is a contract. Moving `bus.o`, `host.o`, or `core.o` out of `mmc_core` would break core initialization. `mmc_block` must include both `block.o` and `queue.o`; compiling one without the other would leave unresolved request-queue symbols.

## Test/Build Signals
Expected signals include `mmc_core.o` containing the common protocol files, `debugfs.o` present only with `CONFIG_DEBUG_FS`, `crypto.o` only with `CONFIG_MMC_CRYPTO`, and `mmc_block.o` linked from both block and queue objects when `CONFIG_MMC_BLOCK` is enabled.
