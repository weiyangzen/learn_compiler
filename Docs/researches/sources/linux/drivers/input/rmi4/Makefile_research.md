# Research: sources/linux/drivers/input/rmi4/Makefile

## Purpose

This Makefile maps RMI4 Kconfig symbols to the core object bundle, compiled function-handler objects, and physical transport modules.

## Important APIs/Data Structures

- `obj-$(CONFIG_RMI4_CORE) += rmi_core.o` builds the aggregate core module/object.
- `rmi_core-y` includes `rmi_bus.o`, `rmi_driver.o`, and `rmi_f01.o` as mandatory core pieces.
- Conditional `rmi_core-$(CONFIG_...)` lines add function handlers such as F03, F11, F12, F1A, F21, F30, F34, F3A, F54, and F55.
- Transport objects are built separately for `CONFIG_RMI4_I2C`, `CONFIG_RMI4_SPI`, and `CONFIG_RMI4_SMB`.

## Control Flow

- Kbuild expands `rmi_core-y` and `rmi_core-$(CONFIG_*)` into the contents of `rmi_core.o`.
- Physical transports compile as separate objects/modules controlled by their transport symbols.
- Function-handler availability at runtime follows which objects were linked into `rmi_core.o`.

## Dependencies

- Depends on symbols defined by `Kconfig` in the same directory.
- Depends on the listed `.c` files existing and exporting handler symbols consumed by `rmi_bus.c`.
- Transport objects depend on their bus subsystems outside this file.

## Integration Points

- Integrates RMI4 core and function handlers into kernel build output.
- Determines which handler declarations in `rmi_bus.c` can be registered through the static function-handler array.
- Separates logical RMI core/function support from physical bus transports.

## Risks

- Omitting a mandatory core object would break RMI device registration or probing.
- Adding a function handler in code without adding it here prevents it from being built.
- Mismatch between Kconfig options and Makefile conditionals can create unresolved symbols or silently unavailable functions.

## Test/Build Signals

- Build signal: `rmi_core.o` links with `rmi_bus.o`, `rmi_driver.o`, `rmi_f01.o`, and selected function objects.
- Configuration signal: toggling a function Kconfig symbol changes the linked `rmi_core` contents.
- Runtime signal: only function handlers compiled through this file can bind to enumerated RMI functions.
