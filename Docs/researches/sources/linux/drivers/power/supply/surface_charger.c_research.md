# Research: sources/linux/drivers/power/supply/surface_charger.c

## Purpose
This SSAM power-supply driver exposes the Surface AC adapter state as a `POWER_SUPPLY_TYPE_MAINS` device named `ADP1`. It targets 7th-generation Microsoft Surface devices where AC state is reported by the Surface System Aggregator Module battery target.

## Important APIs and Data Structures
- `struct spwr_ac_device` holds the SSAM device, mutable little-endian adapter state, notifier, `power_supply_desc`, registered `power_supply`, and a mutex protecting state reads.
- `SSAM_DEFINE_SYNC_REQUEST_CL_R()` defines `ssam_bat_get_sta()` for `_STA` health/presence and `ssam_bat_get_psrc()` for platform source status.
- `spwr_ac_props` exposes only `POWER_SUPPLY_PROP_ONLINE`.
- `struct spwr_psy_properties` carries per-match power-supply name and SSAM event registry.

## Control Flow
Probe fetches SSAM match data, allocates `spwr_ac_device`, initializes the notifier and descriptor, validates the SSAM battery target via `_STA`, registers the mains supply, and registers an SSAM event notifier. Property reads lock the device, refresh `_PSR` through `spwr_ac_update_unlocked()`, then report `ONLINE` from the cached state. AC adapter events with command `SAM_EVENT_CID_BAT_ADP` trigger `spwr_ac_recheck()`, which refreshes state and emits `power_supply_changed()` only if it changed. Resume performs the same recheck. Remove unregisters the SSAM notifier.

## Dependencies
The file depends on the power-supply core, SSAM device matching and notifier APIs, `ssam_retry()`, little-endian helpers, and managed device allocation/registration. It assumes SSAM target category `BAT` commands `0x01` and `0x0d` are supported by the platform.

## Integration Points
The driver binds through `surface_ac_match` with `SSAM_SDEV(BAT, SAM, 0x01, 0x01)`. It supplies `BAT1` and `BAT2`, so battery power supplies can link their external power source to `ADP1`. It publishes updates through standard power-supply uevents and participates in system resume through `surface_ac_pm_ops`.

## Risks
`ONLINE` depends on synchronous SSAM transactions during property reads, so slow or failing firmware paths surface directly to sysfs consumers. The event handler intentionally accepts adapter events from all targets and instances; that is robust for observed firmware behavior but may over-notify on unusual SSAM implementations. The state is little-endian in storage, so any future direct arithmetic must preserve conversion through `le32_to_cpu()`.

## Test and Build Signals
Build coverage comes from compiling the SSAM device driver and power-supply core together. Runtime checks should verify `ADP1/online`, plug/unplug uevents, notifier unregister on remove, and resume-time state refresh. Fault-injection or firmware error testing should confirm SSAM transaction failures return errors without leaving the mutex locked.
