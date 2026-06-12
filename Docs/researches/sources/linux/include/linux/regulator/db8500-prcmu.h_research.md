# Research: sources/linux/include/linux/regulator/db8500-prcmu.h

## Purpose
This header defines regulator IDs for ST-Ericsson DB8500 PRCMU-managed power domains and switches.

## Important APIs/Data Structures
`enum db8500_regulator_id` lists voltage regulators such as `VAPE`, `VARM`, `VMODEM`, `VPLL`, SMPS and RF rails, plus several switch regulators for DSP, APIPE, SGA, B2R2/MCDE, and ESRAM domains. `DB8500_NUM_REGULATORS` is the count sentinel.

## Control Flow
There are no functions. The DB8500 regulator driver uses these IDs to map regulator descriptors, constraints, and PRCMU operations.

## Dependencies
The header has no includes and only exports enum constants.

## Integration Points
It integrates DB8500 platform and regulator driver code with the regulator core by providing stable IDs for each PRCMU-controlled supply or switch.

## Risks
ID order is an ABI-like contract between descriptors and platform data. Changing or misusing IDs can connect consumers to the wrong power domain.

## Test/Build Signals
Build signals include DB8500 regulator driver compilation. Runtime signals include correct registration count and successful control of named PRCMU rails/switches.
