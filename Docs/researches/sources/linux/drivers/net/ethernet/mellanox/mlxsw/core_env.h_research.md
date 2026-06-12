# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/core_env.h

## Purpose

This header declares the mlxsw environment subsystem API used by ports, ethtool handlers, thermal/health-related code, and the core. It exposes opaque environment lifecycle functions and operations for module EEPROM, temperature thresholds, reset, power mode, overheat accounting, and port-to-module state tracking.

## Important APIs/Data Structures

- `mlxsw_env_module_temp_thresholds_get()` retrieves module temperature thresholds in millidegrees Celsius.
- `mlxsw_env_get_module_info()` and `mlxsw_env_get_module_eeprom()` implement traditional ethtool module metadata and linear EEPROM reads.
- `mlxsw_env_get_module_eeprom_by_page()` and `mlxsw_env_set_module_eeprom_by_page()` expose page/bank/I2C-address EEPROM access for newer ethtool flows.
- `mlxsw_env_reset_module()` handles ethtool PHY/shared PHY reset semantics for pluggable modules.
- `mlxsw_env_get_module_power_mode()` and `mlxsw_env_set_module_power_mode()` expose ethtool module power mode and policy.
- `mlxsw_env_module_overheat_counter_get()` reports accumulated warning transitions.
- `mlxsw_env_module_port_map()`, `mlxsw_env_module_port_unmap()`, `mlxsw_env_module_port_up()`, and `mlxsw_env_module_port_down()` maintain usage counts and drive AUTO power policy transitions.
- `mlxsw_env_init()` and `mlxsw_env_fini()` manage the opaque `struct mlxsw_env`.

## Control Flow

- Core initialization calls `mlxsw_env_init()` after core, line-card, health, hwmon, and thermal setup are available.
- Port setup maps modules and port admin state through the port map/up/down helpers.
- User-facing ethtool handlers call the module info/eeprom/reset/power APIs with a core pointer, slot index, and module index.
- Core teardown calls `mlxsw_env_fini()` to unregister events, flush queued work, destroy locks, free per-slot state, and free the environment object.

## Dependencies

- Kernel dependency: `linux/ethtool.h` for module EEPROM, reset, and power mode data structures.
- Forward-declared types include `struct ethtool_modinfo`, `struct ethtool_eeprom`, and implementation-used core/netdev/extack types supplied by including code.
- Implementation lives in `core_env.c`; most callers receive the environment handle indirectly through `mlxsw_core`.

## Integration Points

- `core.c` owns the environment object's lifetime and stores it inside `struct mlxsw_core`.
- Spectrum ethtool code can wire these helpers into `get_module_info`, `get_module_eeprom`, page EEPROM operations, reset, and power mode callbacks.
- Port code must call map/unmap/up/down helpers to keep reset and power policy behavior correct.
- Line-card support is internal to the implementation but visible through slot-index parameters in every module API.

## Risks

- The API uses slot and module numeric indexes; callers must pass indexes matching firmware register conventions.
- Port map/up/down calls must be balanced. The header does not enforce reference accounting correctness.
- Some functions take `struct net_device *` for logging while others use extack; callers should provide the right context to get useful user-visible errors.
- EEPROM write access is exposed by page API, so callers must enforce policy and permissions before invoking it.
- `mlxsw_env_fini()` expects a fully initialized environment pointer; partial init failures are handled inside `mlxsw_env_init()`.

## Test/Build Signals

- Build signal: consumers compile with ethtool structures and opaque `struct mlxsw_core` references.
- API signal: ethtool module info/eeprom, page EEPROM, reset, power mode, and overheat counter callbacks can all be wired without direct access to `struct mlxsw_env`.
- Runtime signal: balanced port map/up/down sequences should allow resets only when no mapped/up state violates the documented checks.
