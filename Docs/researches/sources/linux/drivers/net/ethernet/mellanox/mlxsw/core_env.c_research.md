# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/core_env.c

## Purpose

This file implements mlxsw environmental module support: transceiver EEPROM access, module information reporting, temperature thresholds and warning events, module reset, module power-mode policy, overheat counters, port-to-module usage accounting, and line-card activation handling.

## Important APIs/Data Structures

- `struct mlxsw_env` is the environment object stored in `mlxsw_core`. It records core pointer, bus info, maximum module count, slot count, maximum EEPROM transaction length, a line-card mutex, and per-slot `mlxsw_env_line_card` pointers.
- `struct mlxsw_env_line_card` tracks per-slot module count, active state, and a flexible array of `mlxsw_env_module_info`.
- `struct mlxsw_env_module_info` caches overheat counter/state, mapped/up port counts, power mode policy, and PMTM module type.
- Public APIs include module temperature threshold lookup, ethtool module info/eeprom reads, page-based EEPROM get/set, module reset, power mode get/set, overheat counter get, port map/unmap/up/down, and env init/fini.
- Event structs `mlxsw_env_module_temp_warn_event` and `mlxsw_env_module_plug_unplug_event` carry firmware event payloads into ordered workqueue processing.

## Control Flow

- `mlxsw_env_init()` queries MGPIR for main-board module and slot counts, allocates the `mlxsw_env` plus per-slot line-card arrays, registers line-card active/inactive callbacks, registers MTWE temperature warning and PMPE module plug listeners, enables module events for the main board, queries module types, determines maximum MCIA EEPROM read size, and marks the main board active.
- EEPROM info paths first validate that the slot is active and that the module type supports EEPROM. They identify SFP/QSFP/CMIS modules through MCIA reads, then choose ethtool module type and EEPROM length.
- Linear EEPROM reads loop through `mlxsw_env_query_module_eeprom()`, which caps reads to firmware-supported transaction length and handles SFP/QSFP page and I2C-address differences.
- Page-based EEPROM get/set uses `struct ethtool_module_eeprom` page/bank/I2C parameters directly and processes MCIA status into extack errors.
- Module reset validates requested reset flags, slot activity, module type, no administratively-up users, and shared-port reset requirements before setting PMAOS reset.
- Power policy uses cached policy plus hardware access. AUTO policy transitions modules to high power when first mapped port goes up and back to low power when the last port goes down. Inactive line cards cache policy until activation.
- Temperature warning events are received through core event traps, copied into work items, and processed under the line-card lock to update per-module overheat state and counters.
- Line-card activation queries module count, enables module events, records module types, marks the slot active, and applies cached power policies. Inactivation clears active state and module count.

## Dependencies

- Kernel facilities: ethtool module APIs, SFP constants, mutexes, workqueues through `mlxsw_core_schedule_work()`, and netlink extack.
- Local dependencies: `core.h` for core/env access, line-card event ops, trap registration, and workqueue flushing; `core_env.h` for exported declarations; `item.h` and `reg.h` for MCIA/MGPIR/MTMP/MTWE/PMPE/PMAOS/PMMP/PMTM/MTBR register helpers.
- Firmware register dependencies include MCIA, MTMP, MTBR, MTWE, PMPE, PMAOS, MCION, PMMP, PMTM, MGPIR, and MCAM.

## Integration Points

- `core.c` initializes and finalizes this subsystem through `mlxsw_env_init()` and `mlxsw_env_fini()` and exposes it via `mlxsw_core_env()`.
- Spectrum port and ethtool code call module info/eeprom/reset/power APIs for user-facing operations.
- Port lifecycle code calls `mlxsw_env_module_port_map()`, `mlxsw_env_module_port_unmap()`, `mlxsw_env_module_port_up()`, and `mlxsw_env_module_port_down()` to maintain module user counts and power transitions.
- Line-card core code calls registered `got_active` / `got_inactive` callbacks when modular slots change state.
- Core trap/event dispatch delivers MTWE and PMPE events to this file's listeners.

## Risks

- Slot activity and module info are protected by `line_cards_lock`; direct use of helper paths without the mutex can race line-card activation/inactivation.
- `mlxsw_env_module_event_disable()` is currently empty, so event cleanup relies on trap unregistering and inactive-state checks rather than per-module firmware event disable.
- Temperature warning processing notes that MTWE only supports the main board, but the environment object also tracks line-card slots; extending warning support needs slot-aware handling.
- EEPROM page math differs between SFP, QSFP, and CMIS modules. Off-by-one or wrong I2C address selection can return invalid bytes while still producing successful register reads.
- AUTO power policy depends on balanced port up/down and map/unmap counts. Missing a down/unmap call can leave modules in high power or block resets.
- `mlxsw_env_set_module_power_mode_apply()` is called under `line_cards_lock` and performs register accesses; long firmware delays can hold the mutex.

## Test/Build Signals

- Build signal: all exported ethtool/env APIs compile with the current register accessor definitions.
- Init signal: successful `mlxsw_env_init()` requires MGPIR, event registration, main-board event enable, PMTM type queries, and MCAM max-EEPROM-length query.
- ethtool signal: `get_module_info`, linear EEPROM read, page EEPROM read/write, reset, and power mode operations exercise distinct paths.
- Event signal: MTWE events should increment overheat counters only on warning transitions; PMPE plug events should re-enable temperature events for newly plugged modules.
- Line-card signal: activating a slot should populate module count/types, enable events, set active state, and apply cached power policies.
