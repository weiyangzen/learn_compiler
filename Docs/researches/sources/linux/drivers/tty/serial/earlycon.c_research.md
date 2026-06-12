# Research: sources/linux/drivers/tty/serial/earlycon.c

## Purpose
This file implements the generic earlycon registration and setup path used by architecture, command-line, ACPI SPCR, and devicetree early console providers. It parses early console options, maps early MMIO, initializes the boot console object, and invokes provider-specific setup callbacks.

## Important APIs and Data Structures
The file owns a static boot `struct console early_con` and a static `struct earlycon_device early_console_dev`. Key functions are `setup_earlycon()`, `register_earlycon()`, `parse_options()`, `earlycon_map()`, `earlycon_init()`, `param_setup_earlycon()`, `param_setup_earlycon_console_alias()`, and, under OF early flattree support, `of_setup_earlycon()`. It consumes linker-table entries between `__earlycon_table` and `__earlycon_table_end`.

## Control Flow
The `earlycon=` early parameter calls `param_setup_earlycon()`. A non-empty option string is matched against registered earlycon IDs, parsed for I/O type, address, baud, and optional UART clock, mapped if MMIO is present, then passed to the matched provider setup function. If the setup installs a write callback, the boot console is registered. A bare `earlycon` enables ACPI SPCR deferral when configured or scans devicetree chosen stdout. The `console=` early parameter can also route UART aliases into the earlycon setup path. `of_setup_earlycon()` initializes the same static device from flattened devicetree properties such as `reg`, `reg-offset`, `reg-shift`, `reg-io-width`, `current-speed`, and `clock-frequency`.

## Dependencies
The implementation depends on console core, serial core, early parameters, MMIO mapping or fixmap support, OF flattened tree helpers, optional ACPI SPCR integration, and architecture serial defaults such as `BASE_BAUD`.

## Integration Points
Provider files register entries with `EARLYCON_DECLARE()` or `OF_EARLYCON_DECLARE()`, and this file performs matching and common setup. It registers a `CON_BOOT` console named from the provider id, with an index parsed from trailing digits. OF setup is used by devicetree chosen stdout scanning, while command-line setup supports forms such as `<name>,mmio,<addr>,<options>` and `<name>`.

## Risks
Only one static early console can be registered; repeated setup returns `-EALREADY`. Parsing is intentionally simple and provider setup may receive the raw options string only for the documented command-line form. MMIO mapping size is fixed at 64 bytes for command-line setup and 4 KiB for OF setup. Unsupported `reg-io-width` or bad translated addresses reject OF earlycon registration.

## Test and Build Signals
Build signals include earlycon support, optional `CONFIG_FIX_EARLYCON_MEM`, optional `CONFIG_OF_EARLY_FLATTREE`, and optional ACPI SPCR support. Runtime signals include boot messages showing earlycon name/index and MMIO or I/O address, successful matching of provider names, correct OF property handling, and absence of duplicate boot console registration.
