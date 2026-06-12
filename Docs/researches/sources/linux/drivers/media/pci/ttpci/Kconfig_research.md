# Research: sources/linux/drivers/media/pci/ttpci/Kconfig

## Purpose
This Kconfig file defines build-time options for SAA7146-based budget DVB PCI cards: the shared budget core, base budget cards, budget cards with CI, and budget cards with analog video inputs.

## Important APIs and Data Structures
The symbols are `DVB_BUDGET_CORE`, `DVB_BUDGET`, `DVB_BUDGET_CI`, and `DVB_BUDGET_AV`. They are tristate options, allowing built-in, module, or disabled builds.

`DVB_BUDGET_CORE` selects `VIDEO_SAA7146` and `TTPCI_EEPROM`. Child options depend on the core and select demodulator/tuner/media helper drivers when `MEDIA_SUBDRV_AUTOSELECT` is enabled.

`DVB_BUDGET_CI` also depends on `RC_CORE`, reflecting the IR receiver support in `budget-ci.c`. `DVB_BUDGET_AV` selects `VIDEO_SAA7146_VV` and depends on `VIDEO_DEV`.

## Control Flow
There is no runtime flow. The dependency graph determines which objects and helper drivers can be built by the Makefile and kernel configuration system.

## Dependencies
All options depend directly or indirectly on `DVB_CORE`, `PCI`, and `I2C` through the core symbol. Feature-specific options add frontend, tuner, RC, and video-device dependencies.

## Integration Points
The symbols map directly to object lines in the local Makefile: `budget-core.o`, `budget.o`, `budget-ci.o`, and `budget-av.o`. The selected helper symbols correspond to frontends and tuners attached in the budget driver C files.

## Risks
Missing or incorrect `select` lines can produce link errors or runtime frontend attach failures when media subdriver autoselection is expected. The help for `DVB_BUDGET_CI` says Common Interface is not yet supported, while the listed `budget-ci.c` contains CI support; that mismatch can confuse users or maintainers. Dependency ordering matters because `DVB_BUDGET_AV` needs video-device support beyond DVB.

## Test and Build Signals
Configuration tests should cover `m` and `y` builds for all four symbols. Build signals include correct object inclusion through the Makefile and availability of selected frontend/tuner modules. Runtime signals are module names described in help text: `budget`, `budget-ci`, and `budget-av`.
