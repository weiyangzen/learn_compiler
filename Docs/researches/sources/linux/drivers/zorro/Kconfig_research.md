# Research: sources/linux/drivers/zorro/Kconfig

## Purpose
Defines the optional Zorro device-name database configuration.

## Important APIs/data structures
The only symbol in this file is `ZORRO_NAMES`, a boolean depending on `ZORRO`.

## Control flow
Kconfig exposes the prompt when Zorro bus support is enabled and uses the selection to decide whether known Zorro manufacturer/product names are compiled in.

## Dependencies
Depends on the parent `ZORRO` bus configuration from elsewhere in the architecture/driver tree.

## Integration points
Controls whether `names.o` and generated `devlist.h` are used by the Zorro driver build to replace numeric IDs with human-readable names.

## Risks
Disabling it saves kernel image size but degrades `/proc/iomem` and device names to numeric IDs. Incorrect dependency handling could enable name code without the bus core.

## Test/build signals
Build signal is `CONFIG_ZORRO_NAMES` toggling `names.o` in the Makefile; runtime signal is named versus numeric Zorro devices.
