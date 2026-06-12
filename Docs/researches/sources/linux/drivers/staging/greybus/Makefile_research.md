# Research: sources/linux/drivers/staging/greybus/Makefile

## Purpose
`Makefile` maps Greybus Kconfig symbols to built-in or module objects and groups multi-object drivers. It is the build contract for Greybus class drivers, audio components, bridged PHY drivers, and the Arche platform driver.

## Important APIs/data structures
- Adds `ccflags-y += -I$(src)` for local trace/header includes.
- Defines multi-object targets such as `gb-firmware-y`, `gb-audio-module-y`, `gb-audio-codec-y`, `gb-audio-manager-y`, and `gb-arche-y`.
- Uses `obj-$(CONFIG_...) += ...` for each Kconfig-controlled module.

## Control flow
Kbuild reads the object lists, builds component `.o` files into named Greybus modules, and includes those modules when the matching `CONFIG_GREYBUS_*` symbol is `y` or `m`. Audio support is split into codec, module/topology, Greybus protocol, APBridgeA protocol, and manager modules.

## Dependencies
Depends on Kconfig symbols from the sibling `Kconfig` file and on source files under the same directory. Audio manager sysfs support is present but disabled by commented make conditionals that would add `audio_manager_sysfs.o` and define `GB_AUDIO_MANAGER_SYSFS`.

## Integration points
Kconfig symbols integrate here with actual module contents. `CONFIG_GREYBUS_FIRMWARE` pulls both `gb-firmware.o` and shared `gb-spilib.o`; `CONFIG_GREYBUS_SPI` also pulls `gb-spilib.o`. `CONFIG_GREYBUS_ARCHE` builds `gb-arche.o` from platform and APB control files.

## Risks
The optional audio manager sysfs helper is not built by default, so code in `audio_manager_sysfs.c` is dormant unless the commented make logic is restored. Shared object inclusion such as `gb-spilib.o` under multiple options must remain compatible with Kbuild module composition.

## Test/build signals
Build signals are produced module names like `gb-bootrom.ko`, `gb-audio-codec.ko`, `gb-audio-manager.ko`, `gb-audio-gb.ko`, and `gb-arche.ko`. Link failures would expose mismatches between exported symbols and grouped objects.
