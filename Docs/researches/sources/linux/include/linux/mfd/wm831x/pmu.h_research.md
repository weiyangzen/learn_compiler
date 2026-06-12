# Research: sources/linux/include/linux/mfd/wm831x/pmu.h

## Purpose
This header defines WM831x PMU and charger register fields. It covers chip power state, system status, main battery charger controls/status, charger state values, and backup charger controls.

## Important APIs/Data Structures
There are no functions or structs. The important API is the macro set for registers `Power State`, `System Status`, `Charger Control 1`, `Charger Control 2`, `Charger Status`, and `Backup Charger Control`. Each field has mask, shift, and width variants where applicable.

Important fields include `WM831X_CHIP_ON`, `WM831X_CHIP_SLP`, USB current status/limit fields, wall/USB/battery power-source status, charger enable/force/fast-charge controls, current/voltage/time limit fields, charger active/top-off/fault status, and backup battery charger enable/status/limit controls. The charger-state constants encode off, trickle, fast, trickle over-temperature, fast over-temperature, and defective states already shifted into the `CHG_STATE` field position.

## Control Flow
This header implements no control flow. Expected runtime flow is register-oriented: PMU or power-supply drivers read status fields to classify power source and charger state, then write control fields to enable charging, select limits, or configure backup charging. The shifted charger-state constants are compared against a masked status register value.

## Dependencies
The file is self-contained and includes no headers. It depends on the WM831x core register accessors elsewhere to read and update these bit fields.

## Integration Points
The fields integrate with battery charger, backup supply, power-source reporting, PM suspend/shutdown policy, USB current limiting, and thermal/fault handling. Charger interrupts are defined in the IRQ header, while the configuration values for batteries and backup charging are carried in `pdata.h`.

## Risks
Several fields encode electrical limits and timeouts; wrong value translation can over-limit or under-limit charging. Status constants such as `WM831X_CHG_STATE_FAST` are pre-shifted, so callers must avoid shifting them a second time. Charger control fields span multiple registers and should be updated with masked writes to avoid disturbing unrelated PMU state.

## Test/Build Signals
Build coverage comes from drivers including this header for PMU and charger constants. Runtime signals include correct reporting of wall/USB/battery presence, charger state transitions matching hardware, backup charger settings applying correctly, and interrupt/status agreement for charger fault events.
