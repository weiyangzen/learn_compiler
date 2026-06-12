# Research: sources/linux/drivers/staging/nvec/nvec_power.c

## Purpose
Implements NVEC AC and battery power-supply child drivers, exposing charger online state and battery telemetry reported by the embedded controller.

## Important APIs/Data Structures
`struct nvec_power` caches AC state, battery presence/status, voltage/current/capacity/temperature, and strings for manufacturer/model/type. `struct bat_response` overlays EC battery responses. Two `power_supply_desc` objects describe `battery` and `ac`.

## Control Flow
The parent creates two `nvec-power` cells with ids `AC` and `BAT`. AC probe registers a system-status notifier, registers the mains power supply, and starts a five-second poller. Battery probe registers a battery notifier, requests static manufacturing data, and registers the battery supply. The poller alternates AC status requests with round-robin battery telemetry requests. Notifiers update cached fields and call `power_supply_changed()` on presence or AC online changes. Remove cancels polling, unregisters the notifier, and unregisters the relevant power supply.

## Dependencies
Depends on NVEC notifier/write APIs, delayed work, the power-supply subsystem, platform device ids, and EC battery/system command layouts.

## Integration Points
Userspace reads standard power-supply sysfs attributes. The AC supply declares it supplies `battery`. Battery and AC updates arrive through the shared NVEC notifier chain.

## Risks
Global `nvec_bat_psy`, `nvec_psy`, and `counter` assume one EC. String copies trust `res->length - 2` to fit 30-byte buffers. Polling uses asynchronous writes and sleeps, so telemetry can be stale or dropped if the EC is overloaded.

## Test/Build Signals
Expected runtime signals are `/sys/class/power_supply/ac` and `battery`, online changes on AC plug events, sane units for voltage/current/capacity, populated manufacturer/model/type after probe, and no delayed work after removal.
