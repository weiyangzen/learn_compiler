# Research: sources/linux/include/dt-bindings/mfd/palmas.h

## Purpose
Defines external-control pin IDs for Palmas PMIC device-tree bindings.

## Important APIs/Data Structures
The file exposes `PALMAS_EXT_CONTROL_PIN_ENABLE1`, `PALMAS_EXT_CONTROL_PIN_ENABLE2`, and `PALMAS_EXT_CONTROL_PIN_NSLEEP`.

## Control Flow
DTS regulator or PMIC properties select one of these constants; Palmas driver code translates the value into PMIC external-control behavior.

## Dependencies
Self-contained; depends on Palmas PMIC external-control pin numbering.

## Integration Points
Integrated by Palmas MFD/regulator board descriptions where regulators follow enable pins or sleep state.

## Risks
The constants start at 1 and represent hardware pins, not bit masks. Using the wrong selector can couple a regulator to the wrong board-level control signal.

## Test/Build Signals
Signals include DT validation, regulator probe success, and correct regulator enable/suspend behavior when external pins toggle.
