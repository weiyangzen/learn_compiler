# Research: sources/linux/drivers/thermal/broadcom/brcmstb_thermal.c

## Purpose
This Broadcom STB AVS TMON driver exposes TMON hardware temperatures and, where supported, programs hardware low/high thermal interrupt windows.

## Important APIs/Data Structures
`struct brcmstb_thermal_params` captures generation-specific conversion constants and thermal ops. `struct brcmstb_thermal_priv` stores MMIO base, params, thermal zone, and trip state. `avs_tmon_code_to_temp()` and `avs_tmon_temp_to_code()` implement hardware code conversion.

## Control Flow
Probe maps MMIO, loads params from OF match data, registers a thermal zone, and optionally requests a threaded IRQ. `get_temp` reads the current code and converts it. `set_trips` enables low/high trip comparators. The IRQ thread reads interrupt temperature, disables the relevant trip, and calls `thermal_zone_device_update()`.

## Dependencies
The file uses platform resources, OF matching, MMIO accessors, IRQ helpers, min/max, and thermal core APIs.

## Integration Points
Device-tree compatible strings select 8 nm, 16 nm, or 28 nm behavior. Thermal-core trip programming calls `set_trips` when the governor wants interrupt-assisted polling.

## Risks
Conversion constants vary by process node; a wrong compatible causes wrong temperatures. Trip rounding choices matter for avoiding missed low/high crossings. IRQ is optional, so polling-only operation must remain correct.

## Test/Build Signals
Build with `CONFIG_BRCMSTB_THERMAL`. Runtime checks are successful zone creation, valid temp conversion across expected ranges, optional IRQ request success, and trip updates after hardware comparator events.
