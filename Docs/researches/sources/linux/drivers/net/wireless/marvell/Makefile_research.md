# Research: sources/linux/drivers/net/wireless/marvell/Makefile

## Purpose
This Makefile maps Marvell wireless Kconfig symbols to subdirectories and objects. It is the build dispatch layer for Libertas, Libertas Thinfirm, mwifiex, and mwl8k.

## Important APIs/Data Structures
The file uses kbuild `obj-$(CONFIG_...)` assignments. `CONFIG_LIBERTAS` builds the `libertas/` directory, `CONFIG_LIBERTAS_THINFIRM` builds `libertas_tf/`, `CONFIG_MWIFIEX` builds `mwifiex/`, and `CONFIG_MWL8K` builds `mwl8k.o`.

## Control Flow
There is no runtime control flow. During kbuild evaluation, enabled or modular symbols expand the relevant `obj-*` entries into built-in or module targets.

## Dependencies
The Makefile depends on configuration symbols from the Marvell Kconfig files and on the subdirectories or source objects existing at the specified paths.

## Integration Points
It connects the vendor Kconfig menu to compilation. The Libertas subdirectory then has its own Makefile that builds the common `libertas.o` library and transport modules.

## Risks
Wrong symbol names or paths silently omit driver builds or produce kbuild errors. Because `CONFIG_LIBERTAS` selects a directory while transport modules are selected inside that directory, parent and child Makefiles must stay aligned.

## Test/Build Signals
Build with each Marvell config symbol set to built-in and module forms. Expected outputs are the Libertas directory build, Libertas Thinfirm directory build, mwifiex directory build, and `mwl8k.o` when `CONFIG_MWL8K` is enabled.
