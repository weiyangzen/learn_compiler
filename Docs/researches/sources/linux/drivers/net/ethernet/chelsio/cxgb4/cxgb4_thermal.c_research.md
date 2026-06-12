# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_thermal.c

## Purpose
This file registers a Linux thermal zone for a cxgb4 adapter and reports device temperature through firmware diagnostic parameters.

## Important APIs/Data Structures
- `cxgb4_thermal_get_temp()` queries `FW_PARAM_DEV_DIAG_TMP` and returns millidegrees Celsius.
- `cxgb4_thermal_ops` exposes `.get_temp` to the thermal framework.
- A single static `thermal_trip` of type `THERMAL_TRIP_CRITICAL` is used when firmware reports a max temperature threshold.
- `cxgb4_thermal_init()` queries `FW_PARAM_DEV_DIAG_MAXTMPTHRESH`, registers the thermal zone with trips, and enables it.
- `cxgb4_thermal_remove()` unregisters the zone and clears `adap->ch_thermal.tzdev`.

## Control Flow
Initialization first tries to read the critical trip threshold. Older firmware may not support it; in that case it registers with zero trips. It names the zone `cxgb4_<adapter name>`, registers with adapter private data, then enables the zone. On enable failure it unregisters immediately. Temperature reads query firmware every time and reject firmware errors or a zero value.

## Dependencies
The file depends on `cxgb4.h` for adapter state and firmware query helpers, and on Linux thermal framework APIs available through included driver headers.

## Integration Points
Adapter probe should call `cxgb4_thermal_init()` after mailbox access is available. Remove/error paths call `cxgb4_thermal_remove()`. The thermal framework calls back into the driver with `thermal_zone_device_priv()` returning the adapter.

## Risks
The trip object is static and shared across adapters, so multiple adapters with different thresholds could overwrite the global trip temperature before registration uses or reports it. `cxgb4_thermal_get_temp()` returns `-1` instead of a conventional negative errno. On thermal enable failure, `tzdev` is unregistered but not cleared in that branch.

## Test/Build Signals
Runtime signals include a visible thermal zone named for the adapter, temperature values in millidegrees, optional critical trip presence depending on firmware support, and no stale thermal zone after adapter removal or init failure.
