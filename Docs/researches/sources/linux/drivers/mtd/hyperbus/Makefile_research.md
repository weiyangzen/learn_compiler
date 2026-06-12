# Research: sources/linux/drivers/mtd/hyperbus/Makefile

## Purpose
This Makefile maps HyperBus Kconfig symbols to the corresponding framework and controller object files.

## Important APIs/Data Structures
- `obj-$(CONFIG_MTD_HYPERBUS) += hyperbus-core.o`
- `obj-$(CONFIG_HBMC_AM654) += hbmc-am654.o`
- `obj-$(CONFIG_RPCIF_HYPERBUS) += rpc-if.o`

## Control Flow
There is no runtime control flow. Kbuild includes each object when the matching configuration symbol is enabled as built-in or module.

## Dependencies
- Configuration symbols are defined in the adjacent `Kconfig`.
- The object files depend on MTD/CFI/map and controller-specific subsystem symbols selected by Kconfig.

## Integration Points
- Connects the shared HyperBus core and optional controller drivers to the kernel build.
- Allows controller drivers to be built independently of each other while sharing `hyperbus-core.o`.

## Risks
- If a controller is enabled without the core, unresolved symbols would result; the Kconfig nesting prevents normal configurations from doing that.
- The file is intentionally small, so missing future controller objects would silently omit driver builds until added here.

## Test/Build Signals
- `make` output should include the listed objects when their config symbols are enabled.
- Link-time symbol resolution validates that controller drivers can find `hyperbus_register_device()` and `hyperbus_unregister_device()`.
