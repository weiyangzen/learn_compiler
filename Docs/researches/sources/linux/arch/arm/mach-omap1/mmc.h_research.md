# Research: sources/linux/arch/arm/mach-omap1/mmc.h

## Purpose
Small OMAP1 MMC header that defines controller counts and register bases for 15xx/16xx chips and declares the shared MMC registration helper.

## Important APIs/Data Structures
- `OMAP15XX_NR_MMC`, `OMAP16XX_NR_MMC`
- `OMAP1_MMC1_BASE`, `OMAP1_MMC2_BASE`, `OMAP1_MMC_SIZE`
- `omap1_init_mmc()` declaration or empty stub

## Control Flow
- No runtime logic besides the stubbed-out inline when `CONFIG_MMC_OMAP` is disabled.

## Dependencies
- Includes generic MMC host and OMAP MMC platform-data headers.
- Used by board files and `devices.c`.

## Integration Points
- Defines the controller indexing assumptions shared between board-specific MMC policy and the generic `devices.c` registrar.

## Risks
- Board code that assumes controller counts or indices different from these macros will not register correctly.
- The stub API can hide disabled MMC support until runtime.

## Test/Build Signals
- Build signal is successful compilation in both MMC-enabled and MMC-disabled configurations.
- Runtime validation is indirect through expected controller registration and base-resource selection.
