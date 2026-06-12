# Research: sources/linux/include/uapi/linux/usb/charger.h

## Purpose
This header exports enum values describing USB charger type and charger detection state.

## Important APIs/Data Structures
`enum usb_charger_type` distinguishes unknown, standard downstream port, charging downstream port, dedicated charging port, and ACA charger types. `enum usb_charger_state` distinguishes default, present, and absent states.

## Control Flow
USB charger detection code reports a type and state after probing port electrical behavior or platform information. Consumers use the values to choose charging current or policy.

## Dependencies
The file is self-contained.

## Integration Points
It integrates USB core charger detection, power-supply policy, and platform drivers that expose charger status.

## Risks
Unknown/default values must be handled explicitly. Policy code should not assume every port can be classified beyond the exported enum.

## Test/Build Signals
Build signals include enum visibility. Runtime signals include stable charger type/state reporting when devices are connected or removed.
