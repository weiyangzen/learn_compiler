# Research: sources/linux/drivers/media/pci/mantis/Kconfig

## Purpose
Defines Kconfig options for Mantis/Hopper PCI bridge DVB support and the card-specific Mantis and Hopper modules.

## Important APIs/Data Structures
Configuration symbols are `MANTIS_CORE`, `DVB_MANTIS`, and `DVB_HOPPER`. Dependencies include PCI, I2C, INPUT, RC_CORE, DVB_CORE, and optional frontend selections under `MEDIA_SUBDRV_AUTOSELECT`.

## Control Flow
Kconfig has declarative dependency flow: selecting `DVB_MANTIS` or `DVB_HOPPER` requires `MANTIS_CORE` and can auto-select frontend/demodulator support. Help text describes when each option should be enabled.

## Dependencies
Depends on kernel media, DVB, input, remote-control, PCI, and I2C subsystems. Mantis selects several DVB frontends; Hopper selects ZL10353 and PLL support.

## Integration Points
Controls whether objects listed in the local Makefile are built. `CONFIG_DVB_HOPPER` gates `hopper.o`, while `CONFIG_DVB_MANTIS` gates `mantis.o`, both relying on `mantis_core.o`.

## Risks
Missing dependency declarations can produce unresolved symbols or unusable devices. Overbroad auto-selects increase build size; under-selecting frontends can make cards probe without a usable tuner/demodulator.

## Test/Build Signals
Build signals include `allyesconfig`, `allmodconfig`, and minimal configs for each symbol. Runtime signal is module availability matching selected config options.
