# Research: sources/linux/include/linux/regulator/arizona-micsupp.h

## Purpose
This header supplies platform data for the Arizona microphone supply regulator.

## Important APIs/Data Structures
`struct arizona_micsupp_pdata` contains `const struct regulator_init_data *init_data`, the regulator core constraints and consumer mapping for the microphone supply.

## Control Flow
There is no local control flow. Parent platform data is consumed by the micsupp regulator driver during probe.

## Dependencies
The header forward-declares `struct regulator_init_data` and relies on users that need details to include regulator machine headers.

## Integration Points
It integrates Arizona MFD/audio platform configuration with the regulator core for microphone bias/supply control.

## Risks
Incorrect constraints can affect audio microphone power sequencing. Since the pointer is const, callers must ensure the pointed init data outlives probe use.

## Test/Build Signals
Build signals include Arizona micsupp driver compilation. Runtime signals include regulator registration, audio path supply enablement, and constraint validation.
