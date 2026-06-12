# Research: sources/linux/arch/arm/mach-omap1/board-sx1-mmc.c

## Purpose
SX1-specific MMC glue that teaches the generic OMAP1 MMC layer how to switch card power through the board’s Sofia I2C companion chip.

## Important APIs/Data Structures
- `mmc_set_power()`: board callback that toggles `SOFIA_MMC_POWER` in `SOFIA_POWER1_REG`.
- `mmc1_data`: `omap_mmc_platform_data` with one slot, OCR mask, and the power callback.
- `sx1_mmc_init()`: exported board entry point declared in `board-sx1.h`.

## Control Flow
- On MMC power changes, the generic MMC driver invokes `mmc_set_power()`.
- The callback reads the Sofia register over SX1 board I2C helpers, updates the MMC power bit, and writes the value back.
- `sx1_mmc_init()` publishes controller 0 to `omap1_init_mmc()` when `CONFIG_MMC_OMAP` is enabled; otherwise it compiles to an empty stub.

## Dependencies
- Depends directly on `board-sx1.h` for Sofia register/bit definitions and on `mmc.h` for the shared OMAP1 MMC API.
- Indirectly depends on `board-sx1.c` because the I2C byte read/write helpers live there.

## Integration Points
- Integrates the SX1 board policy into the shared `devices.c` MMC registrar instead of open-coding resources.
- The card-cover comment indicates the slot-switch signal is on `OMAP_MPUIO(3)`, but this file only handles power.

## Risks
- Power sequencing is only as reliable as the board-local I2C helper layer; failures propagate directly back to the MMC core.
- Because the callback edits a shared PMIC-style register, unrelated Sofia power bits must remain stable across read-modify-write cycles.

## Test/Build Signals
- Build signal is the presence or absence of the `CONFIG_MMC_OMAP` block.
- Runtime signal is successful MMC registration plus observable power control through the Sofia register path during card insert/use.
