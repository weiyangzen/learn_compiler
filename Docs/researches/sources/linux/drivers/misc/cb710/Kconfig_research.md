# Research: sources/linux/drivers/misc/cb710/Kconfig

## Purpose
This Kconfig file defines configuration options for the ENE CB710/CB720 flash memory card reader core and its debugging support.

## Important APIs/data structures
The important symbols are `CB710_CORE`, `CB710_DEBUG`, and `CB710_DEBUG_ASSUMPTIONS`. `CB710_CORE` is a tristate gated by `PCI`; `CB710_DEBUG` enables developer debug output when the core is present; `CB710_DEBUG_ASSUMPTIONS` is a hidden bool defaulting to yes when the core is not disabled.

## Control flow
Kconfig does not execute runtime code. Its dependency flow determines whether the core can be built, whether debug compilation flags are enabled by the Makefile, and whether assumption-checking code guarded by `CONFIG_CB710_DEBUG_ASSUMPTIONS` is compiled.

## Dependencies
`CB710_CORE` depends on PCI. `CB710_DEBUG` and `CB710_DEBUG_ASSUMPTIONS` depend on `CB710_CORE != n`. The help text notes that separate flash-card format drivers, such as MMC/SD or MemoryStick, are also needed for useful card access.

## Integration points
The symbols feed `sources/linux/drivers/misc/cb710/Makefile`, which builds `cb710.o` and conditionally includes `debug.o`. Runtime integration happens through the PCI core driver and platform child devices selected by code in `core.c`.

## Risks
Enabling only the core does not provide complete card-format functionality; child drivers must also exist. Debug options can increase dmesg volume and assumption checks can expose lifecycle bugs during development, but they should not be treated as normal user-facing features.

## Test/build signals
Build signals are visible through the `cb710` module/object being selected for `CONFIG_CB710_CORE`, `-DDEBUG` being added for `CONFIG_CB710_DEBUG`, and `CONFIG_CB710_DEBUG_ASSUMPTIONS` compiling extra reference-count assertions in `core.c`.
