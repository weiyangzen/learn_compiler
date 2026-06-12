# Research: sources/linux/drivers/misc/keba/Makefile

## Purpose

This Makefile connects the KEBA Kconfig options to their object files. It is the build glue for the CP500 system FPGA driver and the LAN9252 configuration driver.

## Important APIs/Data Structures

- `obj-$(CONFIG_KEBA_CP500) += cp500.o` builds the CP500 PCI/auxiliary driver.
- `obj-$(CONFIG_KEBA_LAN9252) += lan9252.o` builds the LAN9252 SPI configuration driver.

## Control Flow

- During kbuild, enabled tristate options expand the `obj-*` assignments into built-in objects or modules.
- The file has no local logic beyond mapping configuration symbols to compilation units.

## Dependencies

- Depends on `sources/linux/drivers/misc/keba/Kconfig` for the configuration symbols.
- Depends on kbuild's standard `obj-y`/`obj-m` handling.

## Integration Points

- Parent misc-driver Makefiles include this directory when the KEBA subtree is part of the build.
- Module names follow object names, matching Kconfig help text: `cp500` and `lan9252`.

## Risks

- If a source file is renamed without updating this Makefile, the matching Kconfig option will silently fail at build time.
- There are no composite objects here; adding shared KEBA code would require new object aggregation rules.

## Test/Build Signals

- Enabling `CONFIG_KEBA_CP500` should compile `cp500.c`.
- Enabling `CONFIG_KEBA_LAN9252` should compile `lan9252.c`.
- `make M=drivers/misc/keba` style builds should produce only the enabled KEBA objects.
