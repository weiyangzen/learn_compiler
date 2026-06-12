# Research: sources/linux/drivers/ps3/Makefile

## Purpose
This Makefile maps PS3 platform configuration symbols to PS3 driver objects.

## Important APIs/Data Structures
The file builds `ps3-vuart.o`, `ps3av_mod.o` from `ps3av.o` and `ps3av_cmd.o`, `sys-manager-core.o`, `ps3-sys-manager.o`, `ps3stor_lib.o`, and `ps3-lpm.o` under their respective config symbols.

## Control Flow
Kbuild includes each object according to `CONFIG_PS3_VUART`, `CONFIG_PS3_PS3AV`, `CONFIG_PPC_PS3`, `CONFIG_PS3_SYS_MANAGER`, `CONFIG_PS3_STORAGE`, and `CONFIG_PS3_LPM`. The AV driver is a composite module via the `ps3av_mod-y` object list.

## Dependencies
Dependencies are defined by PS3 platform Kconfig symbols outside this file. The source files depend on PS3 LV1 hypercalls, PS3 system bus infrastructure, and PowerPC PS3 firmware support.

## Integration Points
`ps3-vuart.o` provides exported VUART helpers used by `ps3-sys-manager.o` and other VUART port drivers. `sys-manager-core.o` is built for the broader `PPC_PS3` platform, while `ps3-sys-manager.o` provides the VUART-facing manager driver.

## Risks
The Makefile itself performs no dependency validation; symbols must ensure that VUART consumers are not linked without VUART providers. Composite module naming for PS3 AV differs from source filenames.

## Test/Build Signals
Build signals include selected PS3 objects appearing in the build and successful linking of exported VUART/LPM/sys-manager symbols for enabled platform configurations.
