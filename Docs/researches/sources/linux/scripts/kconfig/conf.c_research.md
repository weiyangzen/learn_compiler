# Research: sources/linux/scripts/kconfig/conf.c

## Purpose
This C program implements the line-oriented Kconfig frontend used by `oldconfig`, `syncconfig`, `defconfig`, `randconfig`, `all*config`, `savedefconfig`, and related non-graphical configuration targets.

## Important APIs/Data Structures
`enum input_mode` selects behavior. Static state includes `input_mode`, `indent`, `tty_stdio`, `sync_kconfig`, `conf_cnt`, `line`, and `rootEntry`. Major helpers include `print_help()`, `strip()`, `set_randconfig_seed()`, `randomize_choice_values()`, `conf_set_all_new_symbols()`, `conf_rewrite_tristates()`, `conf_askvalue()`, `conf_string()`, `conf_sym()`, `conf_choice()`, `conf()`, and `check_conf()`.

## Control Flow
`main()` parses long options, parses the Kconfig tree, reads existing or seed configuration depending on mode, applies all-new-symbol policy or tristate rewrites, prompts or checks recursively as required, validates dependency errors, then writes `.config`, `defconfig`, or autoconf outputs. Interactive paths use `conf()` to walk visible menus and prompt for symbols or choices; noninteractive update loops use `check_conf()`.

## Dependencies
It depends on Kconfig internals from `internal.h` and `lkc.h`, libc, getopt, time/random APIs, environment variables `KCONFIG_SEED`, `KCONFIG_PROBABILITY`, `KCONFIG_ALLCONFIG`, and `KCONFIG_NOSILENTUPDATE`.

## Integration Points
The Kconfig Makefile invokes this binary for nearly all non-UI config targets. It calls library functions such as `conf_parse`, `conf_read`, `sym_set_tristate_value`, `conf_write`, and `conf_write_autoconf`.

## Risks
Mode interactions are subtle, especially syncconfig silent updates and `KCONFIG_NOSILENTUPDATE`. Random config probability parsing can abort on invalid values. Prompt loops depend on symbol visibility and changeability.

## Test/Build Signals
Signals are successful `.config` writes, `include/generated` and `include/config` autoconf generation, deterministic `KCONFIG_SEED` output for randconfig, and nonzero exits on parse, dependency, or write errors.
