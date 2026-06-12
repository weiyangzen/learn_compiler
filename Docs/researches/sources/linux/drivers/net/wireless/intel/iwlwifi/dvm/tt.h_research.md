# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/dvm/tt.h

## Purpose

This header defines the DVM thermal throttling interface and the state-machine data used by `tt.c`. It is the shared contract for code that needs to query thermal restrictions or notify the throttling subsystem about temperature and critical-temperature events.

## Important APIs/data structures

- `enum iwl_antenna_ok` describes whether no, single, or multiple antenna streams are allowed.
- `enum iwl_tt_state` names the thermal index states from normal operation through critical-temperature kill.
- `struct iwl_tt_restriction` records allowed TX stream, RX stream, and HT status for a thermal state.
- `struct iwl_tt_trans` records a next state and its low/high temperature range.
- `struct iwl_tt_mgmt` stores the active thermal state, advanced-mode flag, power-mode index, CT-kill toggle, debug previous temperature, allocated tables, and CT-kill timers.
- Prototypes expose throttling initialization, cleanup, handlers, CT-kill entry/exit, and restriction queries.

## Control flow

The header itself has no executable flow. Its types are filled during `iwl_tt_initialize()`, updated by temperature work and CT-kill work, queried from transmit/RXON/power paths, and released by `iwl_tt_exit()`.

## Dependencies

It includes `commands.h` for firmware thermal and power constants used by the state tables and functions. The prototypes rely on `struct iwl_priv` being visible through includers in the DVM driver.

## Integration points

`struct iwl_tt_mgmt` is embedded in `struct iwl_priv` and therefore becomes part of DVM global device state. The public query helpers allow power management, HT configuration, and transmit antenna selection to honor the current thermal state without duplicating threshold logic.

## Risks

The transition and restriction pointers are only valid in advanced thermal mode after successful allocation. Callers should use the exported helpers rather than directly dereferencing `restriction` or `transaction`. Timer members make the structure sensitive to lifecycle ordering during device shutdown.

## Test/build signals

Build signals are successful compilation of DVM files that include this header and no missing declarations for timer-backed thermal helpers. Runtime signals come from `tt.c`: state changes, power-index updates, and CT-kill queue stop/wake behavior.
