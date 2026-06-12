# Research: sources/linux/drivers/gpu/drm/bridge/adv7511/Makefile

## Purpose
The ADV7511 Makefile defines the multi-file composition of the Analog Devices HDMI bridge driver.

## Important APIs/Data Structures
`adv7511-y` always includes `adv7511_drv.o` and `adv7533.o`. Conditional additions include `adv7511_audio.o` under `CONFIG_DRM_I2C_ADV7511_AUDIO` and `adv7511_cec.o` under `CONFIG_DRM_I2C_ADV7511_CEC`. `obj-$(CONFIG_DRM_I2C_ADV7511)` emits the aggregate `adv7511.o`.

## Control Flow
Kbuild includes optional feature objects only when their Kconfig symbols are enabled, while the shared HDMI/I2C and ADV7533 DSI helper code is always part of the main driver.

## Dependencies
It depends on symbols from `adv7511/Kconfig` and on internal declarations in `adv7511.h` to satisfy cross-file references.

## Integration Points
The aggregate object provides one driver module with optional audio and CEC ops compiled in. It is reached from the parent bridge Makefile through `obj-$(CONFIG_DRM_I2C_ADV7511) += adv7511/`.

## Risks
Optional object exclusion must match the stub macros in `adv7511.h`. Any new common helper file must be added to `adv7511-y` or link failures will result.

## Test/Build Signals
Build all feature combinations to verify aggregate linkage. Module inspection should show one ADV7511 driver object regardless of optional feature inclusion.
