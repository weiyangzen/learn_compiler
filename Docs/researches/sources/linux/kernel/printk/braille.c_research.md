# Research: sources/linux/kernel/printk/braille.c

## Purpose
`braille.c` implements the printk-side helpers for parsing braille console command-line options and delegating braille console registration and unregistration to the generic console/braille interfaces.

## Important APIs/Data Structures
- `_braille_console_setup(char **str, char **brl_options)` parses `brl,` and `brl=` prefixes from a `console=` option string.
- `_braille_register_console(struct console *console, struct console_cmdline *c)` marks a console with `CON_BRL` and calls `braille_register_console()` when parsed braille options exist.
- `_braille_unregister_console(struct console *console)` calls `braille_unregister_console()` only for consoles carrying `CON_BRL`.
- `struct console_cmdline` supplies the parsed console index, normal options, and braille-specific options.

## Control Flow
Command-line parsing calls `_braille_console_setup()` before normal console option decoding. A `brl,` prefix selects default braille options and advances the console string. A `brl=` prefix extracts braille options up to the next comma, requires a following port name, NUL-terminates the option segment in place, and leaves the remaining string for normal console parsing. Console registration later calls `_braille_register_console()` to hand the configured console to the braille layer. Unregistration calls `_braille_unregister_console()` to detach a braille console.

## Dependencies
- Includes `linux/console.h` for `struct console`, `CON_BRL`, and braille registration APIs.
- Includes `linux/string.h` for prefix matching and comma search.
- Uses `console_cmdline.h` for the command-line console descriptor.
- Uses `braille.h` for declarations and config-controlled stubs.

## Integration Points
- `printk.c` calls `_braille_console_setup()` from `console_setup()` and `_braille_register_console()` from preferred-console enablement.
- `printk.c` calls `_braille_unregister_console()` from console teardown.
- A successfully registered braille console is not used for normal printk message output; `register_console()` skips normal registration for `CON_BRL`.

## Risks
- `_braille_console_setup()` mutates the command-line string in place, so callers must pass writable boot-parameter storage.
- `brl=` without a following comma-separated port is rejected with `-EINVAL`, which causes the console option to be ignored.
- Braille console behavior is compiled only with `CONFIG_A11Y_BRAILLE_CONSOLE`; otherwise `braille.h` stubs make these helpers no-ops.

## Test/Build Signals
- With `CONFIG_A11Y_BRAILLE_CONSOLE=y`, `console=brl,<port/options>` and `console=brl=<braille-options>,<port/options>` should parse without breaking normal console setup.
- `console=brl=<options>` without a comma and port should log `need port name after brl=` and return an invalid setup result.
- With the config disabled, the same call sites should compile through inline stubs and not set `brl_options`.
