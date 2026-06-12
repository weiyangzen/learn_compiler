# Research: sources/linux/drivers/phy/microchip/Makefile

## Purpose
`Makefile` maps the Microchip PHY Kconfig symbols to the object files built for this directory. It is the build-system bridge between `PHY_SPARX5_SERDES`, `PHY_LAN966X_SERDES`, and their corresponding driver sources.

## Important APIs and Data Structures
- `obj-$(CONFIG_PHY_SPARX5_SERDES) := sparx5_serdes.o` builds the Sparx5/LAN969X SerDes driver object when the symbol is enabled.
- `obj-$(CONFIG_PHY_LAN966X_SERDES) := lan966x_serdes.o` builds the LAN966X SerDes driver object when the symbol is enabled.
- The file uses standard kernel kbuild `obj-*` assignment semantics.

## Control Flow
- During kernel build, kbuild expands each `obj-$(CONFIG_...)` line based on the Kconfig symbol value.
- Built-in (`y`) and module (`m`) selections cause the corresponding object to be compiled and linked according to normal kbuild rules.
- Disabled symbols omit the object.

## Dependencies
- The Makefile depends on symbols declared in `sources/linux/drivers/phy/microchip/Kconfig`.
- The object names correspond to `lan966x_serdes.c` and `sparx5_serdes.c` in the same directory.

## Integration Points
- The parent PHY driver build includes this directory and consumes these `obj-*` entries.
- Kconfig controls whether the LAN966X and Sparx5 source files are compiled.
- The generated objects contain platform drivers that register generic PHY providers.

## Risks
- A mismatched object name would silently break enabled driver builds.
- Using `:=` with one object per symbol is simple, but adding multi-object drivers later would require conversion to composite object syntax.
- The Makefile does not build headers directly; header compile coverage depends on inclusion by the corresponding `.c` files.

## Test and Build Signals
- Enabling `CONFIG_PHY_SPARX5_SERDES` should compile `sparx5_serdes.o`.
- Enabling `CONFIG_PHY_LAN966X_SERDES` should compile `lan966x_serdes.o`.
- Enabling both should compile both objects with no ordering dependency between them.
- Disabling both should leave the directory with no Microchip PHY objects from this Makefile.
