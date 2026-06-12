# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/minimal.c

## Purpose
`minimal.c` implements a lightweight `mlxsw_minimal` driver for I2C-attached systems. It exposes module-oriented Ethernet netdevices and ethtool module operations without the full Spectrum switching feature stack.

## Important APIs/Data Structures
- `struct mlxsw_m` stores core/bus pointers, base MAC, max port/module/slot topology, per-local-port objects, and per-slot linecard mappings.
- `struct mlxsw_m_port` is each netdevice's private state with local port, slot, module, and module offset.
- `struct mlxsw_m_line_card` tracks active state and `module_to_port[]` mapping for a slot.
- `mlxsw_m_driver` is the core driver with init/fini and selected-port removal callback.
- `mlxsw_m_i2c_driver` binds the I2C device ID `mlxsw_minimal` through `mlxsw_i2c_driver_register()`.

## Control Flow
Module init registers the core driver and then the I2C driver. Driver init validates firmware minor/subminor, reads base MAC, allocates linecard and port mapping state from `MGPIR`, registers linecard event callbacks, maps local ports to modules through `PMLP`, and creates netdevices for main-board modules. Netdevice open/stop call environment helpers to bring a module port up/down. Ettool operations forward module EEPROM, page access, reset, and power-mode requests to `core_env`. Linecard activation remaps ports and creates netdevices for that slot; inactivation removes them and unmaps modules.

## Dependencies
The file depends on Linux netdevice, ethtool, I2C module infrastructure, `core.h`, `core_env.h`, and `i2c.h`. It uses register helpers for `SPAD`, `PPAD`, `PMLP`, and `MGPIR`, and core helpers such as `mlxsw_core_port_init()`, `mlxsw_core_port_netdev_link()`, and `mlxsw_core_max_ports()`.

## Integration Points
It is an `mlxsw_core` driver and an I2C client driver. It consumes linecard events from `core_linecards.c`, environmental module APIs from `core_env`, and the I2C transport registration shim. Its `ports_remove_selected` callback is used by linecard unprovisioning to remove ports belonging to a slot.

## Risks
The driver skips clustered ports by tracking only the first local port per module; topology changes need careful validation. Module-to-port mappings use `-1` sentinels and local-port values greater than zero, so CPU/local port zero is intentionally excluded. Firmware compatibility only checks minor/subminor and assumes major denotes chip type. Error unwinds must remove any created netdevices and unmap modules to avoid stale environment mappings.

## Test/Build Signals
Build requires `CONFIG_MLXSW_I2C` for runtime binding, though the code compiles against the registration stub. Runtime signals include successful firmware version validation, registered `mlxsw_minimal` netdevices, functional ethtool module EEPROM/page/power/reset operations, and netdevices appearing/disappearing on linecard activation changes.
