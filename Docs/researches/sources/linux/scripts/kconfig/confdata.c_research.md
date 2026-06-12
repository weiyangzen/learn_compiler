# Research: sources/linux/scripts/kconfig/confdata.c

## Purpose
`confdata.c` owns Kconfig configuration file I/O. It reads `.config`-style files into `struct symbol` defaults, detects dirty state, writes minimal defconfigs, writes full `.config`, and generates build-facing auto configuration outputs such as `include/config/auto.conf`, `include/generated/autoconf.h`, and `include/generated/rustc_cfg`.

## Important APIs/Data Structures
- Public APIs include `conf_read_simple()`, `conf_read()`, `conf_write_defconfig()`, `conf_write()`, `conf_write_autoconf()`, `conf_get_configname()`, `conf_set_changed()`, `conf_get_changed()`, `conf_set_changed_callback()`, `conf_set_message_callback()`, and `conf_errors()`.
- `autoconf_cmd` is a global `struct gstr` dependency-command buffer emitted beside auto.conf.
- `conf_filename`, `conf_lineno`, and `conf_warnings` track read diagnostics.
- `comment_style` selects shell-comment or C-comment headings for generated files.
- Environment variables are part of the API surface: `KCONFIG_CONFIG`, `KCONFIG_AUTOCONFIG`, `KCONFIG_AUTOHEADER`, `KCONFIG_RUSTCCFG`, `KCONFIG_DEFCONFIG_LIST`, `KCONFIG_WARN_UNKNOWN_SYMBOLS`, `KCONFIG_WERROR`, and `KCONFIG_OVERWRITECONFIG`.

## Control Flow
`conf_read_simple()` opens a named config or falls back through `KCONFIG_CONFIG` and `KCONFIG_DEFCONFIG_LIST`, resets the requested default slot, parses `CONFIG_FOO=value` and `# CONFIG_FOO is not set`, then stores values through `conf_set_sym_val()`. `conf_read()` wraps this for user defaults, recalculates all symbols, and marks the configuration changed when saved values differ from calculated writable values.

Output flow splits by target. `conf_write_defconfig()` walks menu entries and writes only user-visible deviations from defaults. `conf_write()` writes a complete `.config` through the finalized menu tree, using a temporary file unless overwrite mode is requested, then compares old and new content with `is_same()`. `conf_write_autoconf()` writes the command dependency file, recalculates all symbols, touches per-symbol dependency sentinels for changed auto.conf entries, then writes C, Rust, and auto.conf outputs in that order.

## Dependencies
The file depends on `internal.h` for symbol iteration and expression invalidation, `lkc.h` for symbol/menu APIs, `xalloc.h`, POSIX file APIs, `mmap`, and standard C I/O/string functions. It relies on `zconf_fopen()` from the lexer/parser side and on symbol helpers such as `sym_find()`, `sym_calc_value()`, `sym_get_string_value()`, `sym_string_valid()`, and `sym_is_changeable()`.

## Integration Points
Front ends call `conf_read()` at startup, `conf_write()` on save, and `conf_write_autoconf()` when generated build headers must be refreshed. The build system consumes auto.conf, autoconf.h, rustc_cfg, and the `.cmd` dependency file. Symbol state changes propagate through `conf_set_changed_callback()`, which GUI/TUI front ends use to enable save actions.

## Risks
This code is sensitive to path truncation, parent-directory creation, and partial writes. The read path mutates line buffers in place and treats unknown symbols differently for user config versus auto.conf. String escaping differs between `.config`, auto.conf, C headers, and Rust cfg output, so changes can break one consumer while leaving others valid. Dirty-state logic depends on accurate `SYMBOL_WRITE`, `SYMBOL_DEF_*`, and calculated symbol values.

## Test/Build Signals
Useful signals include successful `make oldconfig`, `make menuconfig`, `make defconfig`, and `make prepare` style flows. Regression checks should compare `.config`, `include/config/auto.conf`, `include/generated/autoconf.h`, and `include/generated/rustc_cfg` for boolean, tristate, string, int, and hex symbols. Warning paths are exercised with malformed config lines, unknown symbols, invalid typed values, and `KCONFIG_WERROR`.
