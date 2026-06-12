# Research: sources/linux/drivers/net/ethernet/fungible/Makefile

## Purpose
Connects Fungible Kconfig symbols to their kbuild subdirectories.

## Important APIs/Data Structures
- `obj-$(CONFIG_FUN_CORE) += funcore/` includes the common Fungible core service module.
- `obj-$(CONFIG_FUN_ETH) += funeth/` includes the Fungible Ethernet driver.

## Control Flow
During kbuild, enabled tristate symbols decide whether kbuild descends into `funcore` and/or `funeth`. Since `FUN_ETH` selects `FUN_CORE`, a normal Ethernet build includes both directories.

## Dependencies
Depends on the top-level Fungible Kconfig. The actual object lists and include flags are declared in the subdirectory Makefiles.

## Integration Points
Bridges `drivers/net/ethernet/fungible/Kconfig` to `funcore/Makefile` and `funeth/Makefile`.

## Risks
The Makefile assumes Kconfig keeps core and Ethernet ordering coherent. If a future driver uses `FUN_CORE` without `FUN_ETH`, this file supports that, but any missing select would omit the common module and cause unresolved references in consumers.

## Test/Build Signals
With `CONFIG_FUN_CORE=m`, kbuild should enter `funcore/` and produce `funcore.o`/module output. With `CONFIG_FUN_ETH=m`, it should enter both `funcore/` and `funeth/`.
