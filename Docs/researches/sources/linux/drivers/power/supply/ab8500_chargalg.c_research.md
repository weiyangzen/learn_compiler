# Research: sources/linux/drivers/power/supply/ab8500_chargalg.c

## Purpose

This file implements the AB8500 charging algorithm power-supply driver. It observes battery, AC, USB, BTEMP, and fuel-gauge power supplies, runs a state machine for normal charging, maintenance charging, thermal/voltage/fault protection, safety timers, watchdog handling, and exposes aggregate charging status and health.

## Important APIs/Data Structures

- `enum ab8500_chargalg_states` defines initialization and steady states for handheld, charger-not-ok, hardware thermal protection, normal charging, recharge wait, maintenance phases, temperature limits, over-voltage protection, safety timer expiry, battery removal, and watchdog expiry.
- `struct ab8500_chargalg` stores status, timers, hysteresis, current-maximization data, charger/battery snapshots, shared `ab8500_bm_data`, discovered `ux500_charger` AC/USB handles, event flags, workqueue items, hrtimers, and the registered power supply.
- `struct ab8500_chargalg_events` is the event matrix that drives state transitions.
- `ab8500_chargalg_algorithm()` is the central state-machine executor.
- `ab8500_chargalg_get_ext_psy_data()` scans external power supplies and updates charger handles, connection state, voltage/current readings, battery data, and health/fault events.

## Control Flow

Probe allocates state, attaches the global AB8500 battery-management data, initializes safety and maintenance hrtimers, initializes periodic/watchdog/immediate work, sets `prev_conn_chg` to force initial charger detection, registers the `ab8500_chargalg` power supply, stores driver data, and registers as a component. Component bind creates an ordered workqueue and starts the periodic algorithm immediately.

Each algorithm pass scans all relevant power supplies, checks end-of-charge criteria, updates temperature and charger-voltage events, detects charger connection changes, optionally verifies charger enable state, applies high-priority fault transitions, logs the current snapshot, and executes the current state. Normal charging starts the selected AC or USB charger with battery-info voltage/current limits, starts the safety timer, resets maintenance state, and initializes current maximization. Full charge enters maintenance A/B if configured, or waits for recharge. Fault states stop charging until their event clears. Watchdog work periodically calls the active charger's `kick_wd()` op, and hrtimer callbacks queue immediate algorithm execution when safety or maintenance timers expire.

## Dependencies

The driver depends on the component framework, workqueues, hrtimers, power-supply class, notifier-related power-supply change callbacks, AB8500 MFD/chip revision helpers, shared data from `ab8500-bm.h`, and the `ux500_charger` abstraction from `ab8500-chargalg.h`. It expects external battery, AC, USB, BTEMP, and fuel-gauge supplies to expose the properties it scans.

## Integration Points

The registered power supply is named `ab8500_chargalg` and declares `ab8500_fg` as a supplicant. Other supplies identify this driver through their `supplied_to` lists; the algorithm scans those supplies to discover `ux500_charger` objects for mains and USB, battery voltage/current/capacity/temperature, charger online/present/health, CV mode, and VBUS collapse. It uses `ab8500_bm_data` for all charging limits, safety timers, maintenance settings, hysteresis, and current maximization.

## Risks

The algorithm assumes external supplies use consistent units and property semantics; for example `VOLTAGE_AVG` on charger supplies indicates CV mode and `CURRENT_AVG` on USB indicates VBUS collapse. Discovery of `ux500_charger` is based on power-supply type and driver data conventions, so incompatible supplies can break callbacks. The state machine is event-heavy and queue-driven, making race analysis dependent on workqueue ordering and power-supply callbacks. Safety and maintenance behavior depends on battery-info defaults when device-tree data is incomplete.

## Test/Build Signals

With `CONFIG_AB8500_BM`, this source builds into the AB8500 battery-management object group. Runtime signals include successful registration of `ab8500_chargalg`, component bind creating `ab8500_chargalg_wq`, immediate periodic work execution, visible transitions in debug logs, active watchdog kicks while a charger is online, correct `STATUS` and `HEALTH` property reports, and charger enable/update callbacks invoked through `ux500_charger_ops`.
