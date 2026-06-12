# Research: sources/linux/drivers/power/supply/wm831x_backup.c

## Purpose
This platform driver exposes and optionally configures the WM831x PMIC backup battery charger as a battery-class power supply.

## Important APIs and Data Structures
- `struct wm831x_backup` stores the parent WM831x handle, registered supply, dynamic descriptor, and generated name.
- `wm831x_config_backup()` maps `struct wm831x_backup_pdata` charger settings to `WM831X_BACKUP_CHARGER_CONTROL`.
- `wm831x_backup_props` exposes status, backup battery voltage, and presence.
- AUXADC reading uses `wm831x_auxadc_read_uv()` with `WM831X_AUX_BKUP_BATT`.

## Control Flow
Probe allocates state, calls `wm831x_config_backup()` best-effort, constructs a supply name with optional PMIC instance suffix, fills the descriptor, and registers the backup battery supply. Property reads first read `WM831X_BACKUP_CHARGER_CONTROL`, then report charging/presence from `WM831X_BKUP_CHG_STS` or read backup battery voltage through AUXADC.

## Dependencies
The driver depends on WM831x MFD core, PMU and platform-data definitions, AUXADC support, protected register lock/unlock helpers, and the power-supply core.

## Integration Points
It binds as platform driver `wm831x-backup` under the WM831x MFD. Platform data can enable charging, set constant-voltage behavior, voltage limit, and current limit.

## Risks
Configuration errors are intentionally ignored by probe, so the device can register while charger setup failed. Presence is inferred from charger status, not a direct battery detect result, which may not distinguish absent from not charging. Invalid platform voltage/current settings log errors but still proceed with whatever register bits were accumulated.

## Test and Build Signals
Build requires WM831x MFD headers and power-supply support. Runtime tests should validate platform-data mapping, protected-register write failures, voltage reads, instance-specific naming, and behavior when no backup charger configuration is supplied.
