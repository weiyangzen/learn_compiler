# Research: sources/linux/drivers/gpu/nova-core/Makefile

## Purpose
This Makefile hooks Nova Core into the kernel build system by adding the driver object when `CONFIG_NOVA_CORE` is enabled.

## Important APIs and Data Structures
The single build rule is `obj-$(CONFIG_NOVA_CORE) += nova_core.o`. The target name matches the module name described by Kconfig.

## Control Flow
During kbuild evaluation, `CONFIG_NOVA_CORE=y` links `nova_core.o` into the built-in image and `CONFIG_NOVA_CORE=m` builds it as a loadable module. Disabled configs omit it.

## Dependencies
This file depends on kbuild's Rust object handling and on the module composition metadata generated elsewhere in the Nova Core crate. It is driven entirely by the Kconfig symbol.

## Integration Points
The Makefile is the build-system bridge between `drivers/gpu/nova-core/` source files and the kernel object list. It relies on kbuild to discover the Rust crate/module contents associated with `nova_core.o`.

## Risks
The file is intentionally minimal. The main risk is name drift between Kconfig help text, module metadata, and the object target. If the Rust module layout changes, kbuild integration may need more explicit object lists.

## Test/Build Signals
Signals are successful `make` builds for `CONFIG_NOVA_CORE=m` and `CONFIG_NOVA_CORE=y`, and absence of the object when the option is unset.
