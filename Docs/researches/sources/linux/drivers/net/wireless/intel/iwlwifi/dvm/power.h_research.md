# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/dvm/power.h

## Purpose
`power.h` declares the DVM power-management state stored inside `struct iwl_priv` and the public functions used to initialize, build, and apply firmware power modes.

## Important APIs/Data Structures
`struct iwl_power_mgr` stores the currently active firmware sleep command, the next pending sleep command, a debug sleep-level override, and whether PCI/bus power management is supported. The public APIs are `iwl_power_set_mode()`, `iwl_power_update_mode()`, and `iwl_power_initialize()`.

`iwl_power_set_mode()` accepts an explicit `struct iwl_powertable_cmd` and a force flag. `iwl_power_update_mode()` computes the command from current driver/mac80211 state. `iwl_power_initialize()` seeds defaults at probe.

## Control Flow
This header only declares control points. The typical flow is startup initializes `priv->power_data`, firmware alive calls `iwl_power_update_mode(..., true)`, mac80211 or internal state changes call power update again, and explicit paths such as WoWLAN may force a specific mode by passing a constructed command through `iwl_power_set_mode()`.

## Dependencies
The header includes `commands.h` for `struct iwl_powertable_cmd` and command flag definitions. It relies on `struct iwl_priv` being declared before use by consumers, usually through `dev.h` include ordering.

## Integration Points
`dev.h` embeds `struct iwl_power_mgr` in `struct iwl_priv`. `main.c` initializes and updates power during probe/alive. `lib.c` forces power update in WoWLAN suspend. `power.c` provides the implementation and uses thermal, BT, scan, transport, and mac80211 state.

## Risks
Because this state is cached, stale `sleep_cmd` or `sleep_cmd_next` values can suppress needed firmware updates or apply deferred scan-time power settings incorrectly. The debug override is an integer and must be validated by implementation code before indexing power tables. Consumers should hold the expected locks before calling mode-setting APIs.

## Test/Build Signals
Compilation should verify that `commands.h` provides the power command type and that `struct iwl_power_mgr` embeds cleanly in `struct iwl_priv`. Runtime signals are covered by `power.c`: initialized default state, successful forced update after alive, scan deferral, WoWLAN power mode, and no duplicate command sends for unchanged sleep commands.
