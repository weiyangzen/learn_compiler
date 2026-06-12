# Research: sources/linux/kernel/printk/braille.h

## Purpose
`braille.h` provides the config-dependent internal interface between printk console command-line handling and braille console support. It exposes real helper declarations when braille consoles are enabled and inline no-op stubs otherwise.

## Important APIs/Data Structures
- `braille_set_options(struct console_cmdline *c, char *brl_options)` stores parsed braille options into `struct console_cmdline` only when the braille config is enabled.
- `_braille_console_setup(char **str, char **brl_options)` parses braille prefixes from `console=` strings.
- `_braille_register_console(struct console *console, struct console_cmdline *c)` bridges printk console registration to the braille layer.
- `_braille_unregister_console(struct console *console)` bridges printk console unregistration to the braille layer.
- The header relies on `struct console_cmdline` and `struct console` being known to including code.

## Control Flow
The header itself has no runtime flow beyond inline functions. Under `CONFIG_A11Y_BRAILLE_CONSOLE`, `braille_set_options()` writes `c->brl_options` and the remaining helper bodies are supplied by `braille.c`. Without that config, all helpers return success or do nothing, allowing common printk code to call them unconditionally.

## Dependencies
- Controlled by `CONFIG_A11Y_BRAILLE_CONSOLE`.
- Uses `struct console_cmdline` from `console_cmdline.h`.
- Uses `struct console` from console headers included by callers.
- Paired with `braille.c` for non-stub helper definitions.

## Integration Points
- `printk.c` uses this header in console command-line parsing, preferred-console enabling, and console unregistration.
- `braille.c` includes this header to provide the real implementations declared here.
- The no-op stubs preserve the same call graph for kernels without braille support.

## Risks
- Because the disabled-config stubs always return success, behavior differences are silent unless tests cover both configurations.
- Callers must include or otherwise know `struct console_cmdline` before using `braille_set_options()`.
- Real helper prototypes are only visible when the config is enabled, so mismatched prototypes between this header and `braille.c` would surface only in that build.

## Test/Build Signals
- `CONFIG_A11Y_BRAILLE_CONSOLE=y` should compile `braille.c` and expose the real helper functions.
- `CONFIG_A11Y_BRAILLE_CONSOLE=n` should still compile `printk.c` because this header supplies all needed stubs.
- A build warning about incomplete `struct console_cmdline` or `struct console` would indicate include-order misuse.
