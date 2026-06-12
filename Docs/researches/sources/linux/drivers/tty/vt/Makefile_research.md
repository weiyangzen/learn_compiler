# Research: sources/linux/drivers/tty/vt/Makefile

## Purpose
This Makefile defines the virtual-terminal build rules. It selects VT runtime objects, console translation objects, generated default keymap and console-map sources, and optionally regenerated Unicode helper tables.

## Important APIs/data structures
The key Kbuild variables are `FONTMAPFILE`, `obj-$(CONFIG_VT)`, `obj-$(CONFIG_CONSOLE_TRANSLATIONS)`, `clean-files`, `hostprogs`, `quiet_cmd_conmk`, `cmd_conmk`, `GENERATE_KEYMAP`, and `GENERATE_UCS_TABLES`. Generated or shipped artifacts include `consolemap_deftbl.c`, `defkeymap.c`, `ucs_width_table.h`, `ucs_recompose_table.h`, and `ucs_fallback_table.h`.

## Control flow
When `CONFIG_VT` is enabled, Kbuild includes `vt_ioctl.o`, `vc_screen.o`, `selection.o`, `keyboard.o`, `vt.o`, and `defkeymap.o`. When `CONFIG_CONSOLE_TRANSLATIONS` is enabled, it builds `consolemap.o`, `consolemap_deftbl.o`, and `ucs.o`.

The host tool `conmakehash` is built and used to convert `cp437.uni` into `consolemap_deftbl.c`. `defkeymap.o` depends on `defkeymap.c`; by default this comes from shipped sources, but defining `GENERATE_KEYMAP` regenerates it with `loadkeys --mktable --unicode`. `ucs.o` depends on generated or shipped UCS width, recomposition, and fallback headers. Defining `GENERATE_UCS_TABLES` runs the Python table generators, with value `2` passing `--full` to the recomposition generator.

## Dependencies
The file depends on Kbuild host program support, `cp437.uni`, `conmakehash.c`, optional `loadkeys`, Python 3, and the VT C sources that include the generated headers. It also depends on config symbols `CONFIG_VT` and `CONFIG_CONSOLE_TRANSLATIONS`.

## Integration points
This Makefile connects the VT runtime to build-time data generation. `consolemap.c` consumes `consolemap_deftbl.c` symbols for the default font Unicode map. `ucs.c` consumes the UCS generated headers. `keyboard.c` and VT input handling consume the generated default keymap.

## Risks
Regenerating keymaps or UCS tables can make builds depend on host tool versions and installed Python modules. Default shipped files avoid that dependency for normal builds. Object selection must match configuration symbols; missing `consolemap_deftbl.o` or UCS headers breaks console translation builds. `clean-files` must include generated outputs so stale tables do not survive across configuration changes.

## Test/build signals
Build with `CONFIG_VT=y` and `CONFIG_CONSOLE_TRANSLATIONS=y`. Also test optional regeneration with `GENERATE_KEYMAP=1`, `GENERATE_UCS_TABLES=1`, and `GENERATE_UCS_TABLES=2`. Clean builds should remove generated files listed in `clean-files`, and generated `consolemap_deftbl.c` should rebuild when `cp437.uni` or `conmakehash` changes.
