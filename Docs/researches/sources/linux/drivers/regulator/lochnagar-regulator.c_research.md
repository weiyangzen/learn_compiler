# Research: sources/linux/drivers/regulator/lochnagar-regulator.c

## Purpose
This platform driver registers regulators on Cirrus Logic Lochnagar2 boards: MICVDD, MIC1VDD, MIC2VDD, and VDDCORE. It handles voltage ranges for MICVDD/VDDCORE and special analogue-path updates for microphone bias supplies.

## Important APIs/Data Structures
`lochnagar_regulators[]` defines descriptors with OF match names, supply names, enable/vsel registers, masks, linear ranges, delays, and ops. `lochnagar_micbias_of_parse()` parses `cirrus,micbias-input` and updates analogue path source selection. Micbias enable/disable wrappers call regmap helpers and then `lochnagar_update_config()` under `analogue_config_lock`.

## Control Flow
Probe retrieves the parent `struct lochnagar`, chooses a descriptor with `device_get_match_data()`, and registers it with the parent regmap and driver data. Micbias enable/disable paths lock the analogue configuration, update the enable bit, refresh Lochnagar configuration, and unlock.

## Dependencies
The driver depends on Lochnagar MFD structures and register headers, OF compatible strings for each regulator, regmap, mutexes, and regulator machine/OF support.

## Integration Points
Each regulator is matched by a separate OF compatible entry carrying descriptor data. Micbias regulators also integrate with Lochnagar analogue routing and require source-selection updates during device-tree parsing.

## Risks
Micbias source parsing does not validate the value beyond writing it into the masked field. Configuration updates happen after enable/disable; failures leave hardware register bits already modified. Only Lochnagar2 compatibles are represented.

## Test/Build Signals
Build requires Lochnagar MFD headers. Runtime validation should confirm match-data descriptor selection, MICVDD/VDDCORE voltage range mapping, micbias GPIO/source properties, lock coverage around analogue config updates, and error handling when `lochnagar_update_config()` fails.
