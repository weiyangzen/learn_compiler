# Research: sources/linux/drivers/infiniband/hw/mthca/Kconfig

## Purpose
This Kconfig file defines build-time configuration for the Mellanox InfiniHost/InfiniHost III low-level InfiniBand driver and its optional verbose debug support.

## Important APIs/Data Structures
- `CONFIG_INFINIBAND_MTHCA` selects the `ib_mthca` driver as a tristate module or built-in.
- `CONFIG_INFINIBAND_MTHCA_DEBUG` enables compiled-in debug paths controlled by the runtime `debug_level` module parameter.

## Control Flow
There is no runtime control flow. Kernel configuration resolves whether the mthca driver is built and whether debug logging code is included.

## Dependencies
- The main driver depends on PCI.
- Debug support depends on `INFINIBAND_MTHCA` and is shown conditionally for expert configurations.

## Integration Points
- Feeds the mthca `Makefile`, where `CONFIG_INFINIBAND_MTHCA` controls `ib_mthca.o`.
- `CONFIG_INFINIBAND_MTHCA_DEBUG` controls logging macros in `mthca_dev.h` and the `debug_level` parameter in `mthca_main.c`.

## Risks
- Default-enabled debug support can increase code size and expose extra logging paths, although output remains gated by `debug_level`.
- Missing PCI support prevents the driver from being selectable.

## Test/Build Signals
- `CONFIG_INFINIBAND_MTHCA=m` should produce `ib_mthca.ko`.
- With debug enabled, `mthca_dbg()` calls compile into runtime-gated device logging; without it, they compile away.
