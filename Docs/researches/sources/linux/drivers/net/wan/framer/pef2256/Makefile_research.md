# Research: sources/linux/drivers/net/wan/framer/pef2256/Makefile

## Purpose
`framer/pef2256/Makefile` defines the Kbuild rules for the Lantiq PEF2256 framer provider driver. It turns the implementation file into the `framer-pef2256` object/module when `CONFIG_FRAMER_PEF2256` is enabled.

## Important APIs and Data Structures
The key declarations are `obj-$(CONFIG_FRAMER_PEF2256) += framer-pef2256.o` and `framer-pef2256-objs := pef2256.o`. There are no runtime APIs here; the file defines the module object name and its source-object composition.

## Control Flow
Build flow enters this directory from `framer/Makefile` when `CONFIG_FRAMER_PEF2256` is set. Kbuild compiles `pef2256.c` into `pef2256.o`, then links it as `framer-pef2256.o` for either built-in or module output depending on the tristate value.

## Dependencies
The file depends on the `CONFIG_FRAMER_PEF2256` Kconfig symbol and the presence of `pef2256.c`. Link success also depends on selected libraries from Kconfig, including generic framer, MFD core, and regmap MMIO.

## Integration Points
The resulting object contains the platform driver named `lantiq-pef2256`, the OF match table for `lantiq,pef2256`, exported helper symbols such as `pef2256_get_regmap()`, and the framer provider registration used by consumers.

## Risks
The object list currently has one implementation file, so adding helper files later requires updating `framer-pef2256-objs`. Misalignment between Kconfig selections and linked dependencies would surface as unresolved framer, MFD, or regmap symbols.

## Test and Build Signals
Build signals are creation of `framer-pef2256.o` or `framer-pef2256.ko` with `CONFIG_FRAMER_PEF2256=y/m`. A module build should expose the expected module metadata from `pef2256.c` and load only when its framer-core dependencies are present.
