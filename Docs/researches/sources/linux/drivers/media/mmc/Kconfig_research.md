# Research: sources/linux/drivers/media/mmc/Kconfig

## Purpose
This Kconfig fragment includes MMC/SDIO media adapter configuration under the media subsystem.

## Important APIs/Data Structures
- The file sources `drivers/media/mmc/siano/Kconfig`.

## Control Flow
There is no runtime control flow. It is a build-time include point for MMC media driver options.

## Dependencies
- Depends on the broader media Kconfig tree to source this file.
- Actual option dependencies are delegated to the Siano Kconfig file.

## Integration Points
- Connects SDIO-based Siano media drivers into the top-level media configuration menu.
- Keeps MMC media options separated from PCI, USB, I2C, and platform media driver families.

## Risks
- If this file is not sourced by the parent media Kconfig, SDIO media options become unreachable.
- Additional MMC media subdirectories would need to be sourced here.

## Test/Build Signals
- Kconfig visibility should show the Siano SDIO option when its dependencies are met.
- Build coverage should verify that disabling this include path hides the SDIO driver configuration.
