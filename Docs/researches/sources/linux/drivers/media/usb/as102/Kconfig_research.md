# Research: sources/linux/drivers/media/usb/as102/Kconfig

## Purpose
This Kconfig entry declares the `DVB_AS102` option for Abilis AS102 USB DVB receivers. It controls whether the AS102 driver is built into the kernel, built as a module, or omitted.

## Important APIs/data structures
The main symbol is `config DVB_AS102`, declared as a tristate. Its dependency line requires `DVB_CORE`, `USB`, `I2C`, and `INPUT`. It also selects `FW_LOADER`, which is required by `as102_fw.c` for loading the two Intel HEX firmware blobs.

## Control flow
During kernel configuration, enabling this symbol makes the build system descend into the AS102 Makefile and produce `dvb-as102.o`. The help text tells users that `M` builds the driver as a module.

## Dependencies
The dependencies mirror the implementation: USB transport, DVB demux/frontend registration, I2C-facing frontend support, input stack availability, and firmware loading.

## Integration points
This symbol is consumed by `sources/linux/drivers/media/usb/as102/Makefile`, which maps `obj-$(CONFIG_DVB_AS102)` to the AS102 composite object.

## Risks
The Kconfig requires `INPUT` even though the listed AS102 files do not implement remote-control input handling directly. Changing dependencies can expose unresolved symbols or hide valid configurations, so dependency edits must be checked against both this directory and the frontend headers included from outside this subset.

## Test/build signals
A build with `CONFIG_DVB_AS102=m` should produce `dvb-as102.ko`; with `CONFIG_DVB_AS102=y`, it should link into the kernel image. Configuration testing should confirm that disabling USB, DVB core, I2C, or INPUT makes the symbol unavailable.
