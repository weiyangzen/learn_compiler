# Research: sources/linux/scripts/kconfig/Makefile

## Purpose
This Kbuild makefile defines kernel configuration targets and host tools such as `conf`, `mconf`, `nconf`, `qconf`, and `gconf`.

## Important APIs/Data Structures
Key variables include `Kconfig`, `KBUILD_DEFCONFIG`, `KCONFIG_DEFCONFIG_LIST`, `config-prog` mappings, `simple-targets`, `common-objs`, and host program object lists. The `config_rule` macro creates phony targets for frontend programs.

## Control Flow
Top-level make targets dispatch to `$(obj)/conf` or UI-specific frontends with the selected Kconfig file. Defconfig, fragment merge, localmodconfig, tinyconfig, and testconfig targets orchestrate scripts and recursive make calls. Later sections declare host objects and dependency probes for ncurses, Qt, and GTK frontends.

## Dependencies
It depends on Kbuild host program support, Kconfig C sources, generated lexer/parser outputs, `streamline_config.pl`, `merge_config.sh`, Python pytest for `testconfig`, and UI configuration scripts such as `mconf-cfg.sh`.

## Integration Points
This file is the bridge between `make *config` user targets and Kconfig parsers/frontends. It also exports warning policy through `KCONFIG_WARN_UNKNOWN_SYMBOLS` and `KCONFIG_WERROR`.

## Risks
Frontend build flags are generated files, so ordering matters. Environment `CONFIG_` is explicitly unexported to avoid pollution. Fragment targets fail when no matching architecture fragment exists.

## Test/Build Signals
Signals include successful `make oldconfig`, `defconfig`, UI frontend builds, `testconfig` pytest runs, generated `parser.tab.h` dependencies, and clean help output listing available configuration targets.
