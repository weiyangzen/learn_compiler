# Research: sources/linux/drivers/media/cec/Kconfig

## Purpose
This Kconfig file defines the CEC core, notifier, software-pin, remote-control integration, error-injection, and driver menu entry points for HDMI Consumer Electronics Control support.

## Important APIs/Data Structures
Important symbols are `CEC_CORE`, `CEC_NOTIFIER`, `CEC_PIN`, `MEDIA_CEC_RC`, `CEC_PIN_ERROR_INJ`, and `MEDIA_CEC_SUPPORT`. `MEDIA_CEC_SUPPORT` gates driver-family Kconfig files for I2C, platform, and USB CEC adapters.

## Control Flow
The file defines internal tristate/bool symbols first, then opens the visible `CEC support` menu. Optional RC and pin error-injection features depend on the corresponding core features. If `MEDIA_CEC_SUPPORT` is enabled, the I2C, platform, and USB CEC driver Kconfig files are sourced.

## Dependencies
`MEDIA_CEC_RC` depends on `CEC_CORE` and `RC_CORE` with module/built-in compatibility constraints. `CEC_PIN_ERROR_INJ` depends on `CEC_PIN` and `DEBUG_FS`. Driver submenus define their own bus and platform dependencies.

## Integration Points
This file feeds `drivers/media/cec/Makefile` and `drivers/media/cec/core/Makefile`. Platform and I2C drivers select `CEC_CORE`, `CEC_NOTIFIER`, and/or `CEC_PIN` as needed. The top-level media Kconfig sources this file outside `MEDIA_SUPPORT`, preserving standalone CEC availability.

## Risks
Wrong dependency expressions can create impossible module combinations, especially for RC integration. Enabling pin error injection without debugfs or software-pin support would expose unusable debug interfaces. Hiding `MEDIA_CEC_SUPPORT` incorrectly would make CEC hardware drivers unavailable even when the core can build.

## Test/Build Signals
Useful build signals are configs with CEC core only, CEC plus notifier, CEC GPIO plus pin support, and CEC pin error injection with debugfs. Kconfig should generate consistent symbols that cause the CEC core object and selected driver subdirectories to build.
