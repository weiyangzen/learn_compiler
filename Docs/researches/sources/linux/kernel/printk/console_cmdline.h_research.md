# Research: sources/linux/kernel/printk/console_cmdline.h

## Purpose
`console_cmdline.h` defines the internal `struct console_cmdline` record used by printk to remember console selections from the kernel command line, firmware/platform defaults, and optional braille console parsing.

## Important APIs/Data Structures
- `struct console_cmdline::name[16]` stores a console driver name such as `ttyS`.
- `struct console_cmdline::index` stores the selected console minor or port index.
- `struct console_cmdline::devname[32]` stores a device-name style selector such as a `DEVNAME:0.0` token before the driver name/index are known.
- `struct console_cmdline::user_specified` distinguishes user command-line consoles from platform defaults.
- `struct console_cmdline::options` stores the normal console options substring.
- `struct console_cmdline::brl_options` is present only with `CONFIG_A11Y_BRAILLE_CONSOLE` and stores braille-specific options.

## Control Flow
The header has no executable control flow. `printk.c` fills an array of these structures while parsing `console=` options, updates device-name entries when the matching driver is known, and later matches newly registered consoles against the saved entries.

## Dependencies
- Requires `bool`, normally available from kernel headers included by translation units using this header.
- The optional `brl_options` field is controlled by `CONFIG_A11Y_BRAILLE_CONSOLE`.
- Used with `braille.h` and `braille.c` for braille option storage.

## Integration Points
- `printk.c` owns the `console_cmdline[MAX_CMDLINECONSOLES]` array and uses this structure in `console_setup()`, `add_preferred_console()`, and preferred-console matching.
- `braille.c` reads the stored `brl_options` during console registration.
- Device-name matching fills `name` and `index` later via `match_devname_and_update_preferred_console()`.

## Risks
- Fixed-size `name` and `devname` buffers require careful bounded copies; truncation can affect console matching.
- Conditional `brl_options` changes structure layout across configs, so code must not assume it exists unless guarded or using helper APIs.
- `options` and `brl_options` point into parsed command-line storage rather than owning memory.

## Test/Build Signals
- Console command-line parsing should populate `name`, `index`, `options`, and `user_specified` for ordinary `console=` arguments.
- Device-name style console options should initially use `devname` and later update to a driver `name` and `index`.
- Braille builds should compile with `brl_options` present; non-braille builds should compile without any direct field access outside guards.
