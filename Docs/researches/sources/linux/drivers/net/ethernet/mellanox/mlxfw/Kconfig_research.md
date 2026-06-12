# Research: sources/linux/drivers/net/ethernet/mellanox/mlxfw/Kconfig

## Purpose
This Kconfig file defines `CONFIG_MLXFW`, the Mellanox firmware flashing helper library used by Mellanox network drivers to parse MFA2 firmware images and drive device-specific firmware FSM operations.

## Important APIs And Data Structures
- `config MLXFW` is the build symbol controlling the helper library.
- The symbol is tristate, allowing built-in or module use where consumers can reach it.
- Help text identifies the library role rather than a standalone device driver.
- Source-level consumers use `IS_REACHABLE(CONFIG_MLXFW)` in `mlxfw.h` to expose a real or stub `mlxfw_firmware_flash()`.

## Control Flow
Kconfig selection determines whether the `mlxfw` objects are compiled by the Makefile. When unreachable, the public header supplies an `-EOPNOTSUPP` inline stub so consumers can compile without the library.

## Dependencies
- Firmware loading, devlink flash update, and networking driver consumers are source-level dependencies.
- The directory Makefile consumes `CONFIG_MLXFW`.
- Consumer drivers must select or depend on this symbol when they want firmware flashing support.

## Integration Points
- Mellanox drivers call the public `mlxfw_firmware_flash()` API through devlink flash flows.
- Kconfig reachability controls whether that call links to `mlxfw_fsm.c` or the stub in `mlxfw.h`.
- Module/built-in configuration must be compatible with consumer driver linkage.

## Risks
- Incorrect dependency/reachability rules can produce link failures or unexpectedly disable firmware flashing.
- If consumers assume firmware flashing is always present, the `-EOPNOTSUPP` stub path may be poorly tested.
- Help text should stay clear that this is shared support code, not hardware probing by itself.

## Test/Build Signals
- Build matrix should cover `CONFIG_MLXFW=y`, `m`, and `n` with reachable and nonreachable consumers.
- Runtime signal for disabled support is `-EOPNOTSUPP` from `mlxfw_firmware_flash()`.
- Enabled support should build `mlxfw.o` from the Makefile components.
