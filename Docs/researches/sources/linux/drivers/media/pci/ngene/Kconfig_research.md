# Research: sources/linux/drivers/media/pci/ngene/Kconfig

## Purpose
This Kconfig entry defines the build-time option for Micronas nGene PCIe DVB bridge support.

## Important APIs/Data Structures
- `config DVB_NGENE` is a tristate option named "Micronas nGene support".
- It depends on `DVB_CORE`, `PCI`, and `I2C`.
- It selects a large set of frontend, tuner, LNB, and CI helper drivers when `MEDIA_SUBDRV_AUTOSELECT` is enabled.

## Control Flow
There is no runtime control flow. Kernel configuration chooses built-in, module, or disabled state for the nGene driver. The selected symbols ensure common card variants described in `ngene-cards.c` have their dependent demod/tuner modules available.

## Dependencies
The dependency line requires DVB core services, PCI enumeration, and I2C infrastructure. Auto-selected helpers include STV, Sony/CXD, DRXK, LGDT330X, TDA, MT2131, LNB, and CXD2099 support used by listed nGene card profiles.

## Integration Points
The symbol controls the `ngene.o` module target in the local Makefile. It also influences whether card definitions in `ngene-cards.c`, firmware control in `ngene-core.c`, DVB helpers in `ngene-dvb.c`, and I2C support in `ngene-i2c.c` are compiled.

## Risks
If `MEDIA_SUBDRV_AUTOSELECT` is disabled, users must manually enable matching subdrivers or probe can fail at attach time. The option covers multiple board families with varied hardware, so missing one selected dependency may only affect a subset of PCI IDs.

## Test/Build Signals
Configuration tests should confirm `DVB_NGENE=m` or `y` pulls `ngene.o` and expected helper symbols. Runtime build validation is indirect: missing selected modules typically appears as frontend attach failures in probe logs.
