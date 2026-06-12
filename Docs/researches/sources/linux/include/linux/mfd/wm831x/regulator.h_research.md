# Research: sources/linux/include/linux/mfd/wm831x/regulator.h

## Purpose
This header defines the WM831x regulator and current-sink register field map. It is used by regulator, backlight/current-sink, and fault-monitoring code to enable rails, set voltages, configure sleep/on behavior, report rail status, and select power-good sources.

## Important APIs/Data Structures
There are no function prototypes or structs. The API is a large set of `WM831X_*` register-field macros for current sinks, DCDC enables/status, LDO enables/status, under-voltage/high-current/over-voltage status, DC1-DC4 control, LDO1-LDO11 control, sleep and ON configuration, DVS controls for DC1/DC2, and power-good source registers.

The register sections cover current sink 1 and 2 enable/drive/ramp/current selection, DCDC and LDO enable/status registers, DCDC UV/OV/HC status, LDO UV status including internal LDO, per-DCDC voltage/mode/soft-start/sleep fields, per-LDO voltage/current-limit/sleep fields, and power-good source selection.

## Control Flow
This file has no executable control flow. Runtime flow is driven by regulator consumers and regulator ops elsewhere: enable bits are written in shared enable registers, status bits are read back, voltage selectors are programmed through per-rail control registers, and sleep/ON settings are applied during rail configuration.

## Dependencies
The header is self-contained. It relies on the WM831x core for register I/O and on the Linux regulator framework consumers to translate regulator operations into these masks.

## Integration Points
It integrates with the regulator init arrays in `pdata.h`, the IRQ under-voltage/high-current event IDs in `irq.h`, current-sink LED/backlight use cases, and power-good/fault monitoring. DVS fields in DC1/DC2 pair with `wm831x_buckv_pdata`, which describes the hardware DVS source and expected state.

## Risks
The file contains many repeated field patterns across rails; copy/paste mistakes in consumers can target the wrong rail or register. Enable/status fields are split across aggregate registers, while voltage and sleep fields are per-rail, so read-modify-write operations need precise register selection. Some rails have different capabilities, such as DVS only on selected DCDCs and LDO11 lacking the same control layout as LDO1-LDO10.

## Test/Build Signals
Build signals are successful regulator and LED/backlight driver compilation. Runtime signals include each configured regulator registering with expected constraints, voltage selector round-trips producing the requested voltage, enable/status bits agreeing, suspend sleep settings taking effect, and under-voltage/current-sink interrupts matching fault injection or hardware events.
