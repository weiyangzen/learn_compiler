# Research: sources/linux/drivers/firmware/meson/Kconfig

## Purpose
Defines the Amlogic Meson secure monitor driver configuration.

## Important APIs/data structures
Symbol `MESON_SM` is a tristate option with default `ARCH_MESON`.

## Control flow
Kconfig permits the driver on Meson platforms or compile tests, but requires `ARM64_4K_PAGES`.

## Dependencies
Depends on `ARCH_MESON || COMPILE_TEST` and `ARM64_4K_PAGES`.

## Integration points
Feeds the Meson firmware Makefile to build `meson_sm.o`.

## Risks
The 4 KiB page-size dependency reflects secure-monitor shared-memory assumptions; relaxing it may break mappings.

## Test/build signals
Build with `CONFIG_MESON_SM=y/m` on valid ARM64 page-size configurations.
