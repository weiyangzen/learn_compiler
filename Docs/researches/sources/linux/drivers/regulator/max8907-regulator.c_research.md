# Research: sources/linux/drivers/regulator/max8907-regulator.c

## Purpose
This platform driver registers regulators for the MAX8907 MFD PMIC, including switch/fixed rails, SD regulators, LDOs, backup battery, standby, and OUT5V-style outputs.

## Important APIs/data structures
`struct max8907_regulator` owns a mutable copy of the descriptor array. Descriptor macros build MBATT, LDO, fixed, OUT5V, and BBAT entries. `max8907_matches[]` supports DT regulator matching. Multiple ops tables represent regular software-controlled rails and hardware-controlled variants.

## Control flow
`max8907_regulator_probe()` parses DT, allocates private descriptors, copies the static table, reads chip revision from `MAX8907_REG_II2RR`, adjusts SD1 voltage parameters for revision B, then registers every regulator. Before registration it reads enable/config registers to switch certain descriptors to hardware-control ops when the hardware sequencing bits indicate non-I2C control.

## Dependencies
The file depends on the MAX8907 MFD parent, parent `regmap_gen`, platform data or OF regulator matches, and regulator framework.

## Integration points
It binds as platform driver `max8907-regulator`. Some regulators have their supply set to the MBATT rail name at probe time, linking BBAT/SDBY/VRTC to the battery input.

## Risks
The probe assumes init data exists when assigning `supply_regulator` for dependent fixed rails; malformed platform data or matches could expose null-pointer risk. Hardware-control detection changes ops per descriptor, so register defaults affect consumer-visible capabilities. Revision-specific SD1 voltage handling must remain aligned with silicon revisions.

## Test/build signals
Build with MAX8907 MFD and regulator support. Runtime checks should include all regulator registrations, SD1 voltage table adjustment on revision B, correct MBATT supply propagation, and hardware-control ops selection for LDO/OUT5V rails.
