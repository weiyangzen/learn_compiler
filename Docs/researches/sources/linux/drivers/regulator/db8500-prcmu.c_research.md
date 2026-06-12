# Research: sources/linux/drivers/regulator/db8500-prcmu.c

## Purpose

`db8500-prcmu.c` registers DB8500 PRCMU-controlled power-domain regulators. It exposes SoC power rails and EPOD switches as regulator devices, tracks software enable state, and delegates EPOD state changes to PRCMU firmware calls.

## Important APIs and Data Structures

- `db8500_regulator_ops` implements software-only enable, disable, and is-enabled for rails that affect the active power-state reference count.
- `epod_on[]` and `epod_ramret[]` track EPOD on and RAM-retention requests.
- `db8500_regulator_switch_ops` implements PRCMU-backed EPOD switch enable, disable, and status.
- `dbx500_regulator_info[]` is the static descriptor table for DB8500 voltage rails and switch regulators.
- `struct dbx500_regulator_info` comes from `dbx500-prcmu.h` and stores descriptor, enable state, EPOD ID, RAM-retention flag, and active-power-state exclusion.

## Control Flow

Generic regulator enable/disable toggles `info->is_enabled` and updates the shared active power-state count unless the regulator is excluded. Switch enable/disable calls `enable_epod()` or `disable_epod()` with the descriptor's EPOD ID and RAM-retention mode, then updates software state.

EPOD enable handles full-on and RAM-retention requests independently: RAM retention requests use `EPOD_STATE_RAMRET` only when the EPOD is not already on, while full-on requests always ask PRCMU for `EPOD_STATE_ON`. EPOD disable similarly drops either RAM retention or full-on state and chooses OFF or RAMRET based on the remaining request.

Probe iterates the static descriptor table, fills regulator config with platform init data if present, registers each regulator, and initializes debugfs support through `ux500_regulator_debug_init()`. Remove tears down the debug support.

## Dependencies

- DB8500/UX500 PRCMU MFD API, especially `prcmu_set_epod()` and EPOD IDs/states.
- Regulator framework, platform devices, OF regulator matching, and DB8500 regulator IDs.
- Shared helpers in `dbx500-prcmu.c` and definitions in `dbx500-prcmu.h`.

## Integration Points

- Platform driver name `db8500-prcmu-regulators`, registered via `arch_initcall()`.
- Regulator descriptors include OF match names such as `db8500_vape` and `db8500_sva_mmdsp`.
- Active rail enable/disable integrates with `power_state_active_enable()` and `power_state_active_disable()`.
- Optional debugfs status is provided by the shared DBX500 helper when `CONFIG_REGULATOR_DEBUG` is enabled.

## Risks

- EPOD state arrays are global and indexed by EPOD ID; invalid IDs in descriptor data would corrupt unrelated state.
- Software `is_enabled` state can diverge from firmware or boot-time hardware state if not initialized correctly.
- Active power-state counting can become unbalanced if enable/disable paths are bypassed or error handling changes.
- Descriptor table and platform init-data array must remain in the same order and length.

## Test and Build Signals

- Build with DB8500 PRCMU MFD headers, regulator core, platform devices, and optional `CONFIG_REGULATOR_DEBUG`.
- Probe tests should verify every descriptor registers and OF match names resolve.
- Runtime tests should toggle normal rails and EPOD switches, checking PRCMU calls and active-state count behavior.
- RAM-retention tests should cover on+retention overlap and disable ordering.
