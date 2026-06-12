# Research: sources/linux/drivers/net/mdio/Makefile

## Purpose
Maps MDIO Kconfig symbols to the object files built by kbuild for firmware helpers, hardware bus controllers, library providers, and mux drivers.

## Important APIs/Data Structures
The important structure is the `obj-$(CONFIG_...) += ...` table. It connects symbols such as `CONFIG_MDIO_BITBANG`, `CONFIG_MDIO_I2C`, `CONFIG_MDIO_BUS_MUX`, and `CONFIG_MDIO_REALTEK_RTL9300` to their corresponding `.o` files.

## Control Flow
There is no runtime control flow. kbuild evaluates the config symbols and includes each object as built-in, module, or omitted. Shared helpers like `mdio-cavium.o`, `mdio-mux.o`, and firmware accessors are independently selected.

## Dependencies
Depends on Kconfig to provide valid symbol combinations and on the source files exporting any symbols used by companion drivers.

## Integration Points
This file is the build integration point between `drivers/net/mdio/Kconfig` and actual compilation. It also reveals adjacent MDIO drivers outside this work item, such as `of_mdio.o`, `mdio-thunder.o`, and `mdio-xgene.o`, without requiring research of those files.

## Risks
Missing or mismatched object mapping causes enabled Kconfig options to build nothing, or causes unresolved references when helper modules are not included. Ordering is simple and not expected to carry initialization semantics.

## Test/Build Signals
Useful signals are targeted builds with individual `CONFIG_MDIO_*` symbols as `m` and `y`, plus broad `allmodconfig` builds verifying that each object listed here compiles with its declared dependencies.
