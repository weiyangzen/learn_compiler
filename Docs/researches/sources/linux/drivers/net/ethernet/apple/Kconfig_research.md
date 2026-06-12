# Research: sources/linux/drivers/net/ethernet/apple/Kconfig

## Purpose
- This Kconfig file defines the Apple Ethernet vendor menu and three classic Apple Ethernet driver options.
- It gates MACE, BMAC, and Macintosh AV onboard MACE support behind `NET_VENDOR_APPLE`.

## Important APIs/Data Structures
- `NET_VENDOR_APPLE` is a bool vendor selector defaulting to yes when supported Apple/Mac architectures are present.
- `MACE`, `BMAC`, and `MACMACE` are tristate driver options, each selecting `CRC32`.
- `MACE_AAUI_PORT` is a bool option controlling the default MACE AAUI-versus-TP port behavior.

## Control Flow
- Kernel configuration first evaluates `NET_VENDOR_APPLE`; if enabled, the specific Apple Ethernet device options are shown.
- Selected driver symbols feed the Apple Makefile to build `mace.o`, `bmac.o`, or `macmace.o`.

## Dependencies
- `NET_VENDOR_APPLE` depends on `(PPC_PMAC && PPC32) || MAC`.
- `MACE` and `BMAC` depend on `PPC_PMAC && PPC32`; `MACMACE` depends on `MAC`; all selected drivers require CRC32 support.

## Integration Points
- Connects architecture-specific Apple Ethernet support to the kernel networking configuration system.
- Pairs with `sources/linux/drivers/net/ethernet/apple/Makefile` for object selection.

## Risks
- These options are architecture-specific; dependency mistakes can either hide valid legacy drivers or expose them to impossible builds.
- The vendor selector's default `y` only controls menu visibility and can be misunderstood as enabling drivers directly.

## Test/Build Signals
- Configuration signal is visibility of the Apple device submenu only on matching architectures or configurations.
- Build signal is selected `CONFIG_MACE`, `CONFIG_BMAC`, or `CONFIG_MACMACE` producing corresponding objects.
