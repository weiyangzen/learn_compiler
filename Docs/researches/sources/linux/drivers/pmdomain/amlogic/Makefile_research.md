# Research: sources/linux/drivers/pmdomain/amlogic/Makefile

## Purpose
This Makefile maps Amlogic PM-domain Kconfig symbols to provider objects.

## Important APIs/Data Structures
`CONFIG_MESON_EE_PM_DOMAINS` selects `meson-ee-pwrc.o`; `CONFIG_MESON_SECURE_PM_DOMAINS` selects `meson-secure-pwrc.o`.

## Control Flow
Kbuild includes each object when its tristate symbol is enabled as built-in or module.

## Dependencies
Dependencies are enforced in Kconfig; this file assumes the selected objects can link against generic PM-domain, OF, regmap, reset, clock, or secure-monitor APIs as appropriate.

## Integration Points
It is reached from the top-level PM-domain Makefile's `amlogic/` descent.

## Risks
Object-symbol mismatches break selected provider builds or leave configured drivers unbuilt.

## Test/Build Signals
Build with each Amlogic symbol individually and together, both built-in and module where configuration permits.
