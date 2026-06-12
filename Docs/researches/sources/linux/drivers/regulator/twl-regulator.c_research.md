# Research: sources/linux/drivers/regulator/twl-regulator.c

## Purpose
This file provides regulator support for TWL4030/TW5030/TPS659x0-family PMIC rails. It exposes table-driven LDOs, fixed LDOs, and VDD1/VDD2 SMPS controls through the regulator framework for OMAP-era systems.

## Important APIs and Data Structures
- `struct twlreg_info` contains the PM receiver register base, resource ID, voltage table metadata, state remap value, regulator descriptor, feature flags, and board data.
- `twlreg_read()` and `twlreg_write()` are local wrappers around TWL I2C access.
- Voltage tables such as `VAUX*_VSEL_table`, `VMMC*_VSEL_table`, and `VPLL*_VSEL_table` encode selector-to-millivolt mappings, including unsupported selector markers.
- `TWL4030_ADJUSTABLE_LDO`, `TWL4030_ADJUSTABLE_SMPS`, and `TWL4030_FIXED_LDO` instantiate static `twlreg_info` templates.
- `twl_of_match[]` maps DT compatibles to the correct template.

## Control Flow
Generic enable and disable work by adding or removing the Linux CPU group bit from `VREG_GRP`. Mode changes are sent through the TWL4030 power bus as state-machine messages. Status reads combine group membership and state bits.

Adjustable LDO voltage listing filters unsupported selector values unless the feature flag permits them. LDO set/get operations write or read `VREG_VOLTAGE`; SMPS operations use the TWL4030 SMPS voltage register with a 12.5 mV step from 600 mV.

Probe resolves the OF match template, obtains regulator init data, duplicates the template into managed memory, tightens valid modes and operations, marks selected core rails as always-on, registers the regulator, and writes the resource state remap register.

## Dependencies
- TWL MFD I2C accessors and PM receiver/master register definitions from `linux/mfd/twl.h`.
- Device tree nodes with compatibles such as `ti,twl4030-vaux1` and `ti,twl4030-vdd1`.
- Regulator OF parsing and core operations.
- Hardware power-bus state-machine behavior for mode transitions.

## Integration Points
- Platform driver name and alias are `twl4030_reg`.
- Each regulator is represented as a platform device matched by its DT compatible.
- OMAP board constraints flow in through `of_get_regulator_init_data()`.
- Resource remapping connects regulator API state changes to the PMIC hardware state machine.

## Risks
- Enable/disable assumes no other agent updates `VREG_GRP`; concurrent firmware or bootloader state changes could be overwritten.
- Unsupported voltage selectors are represented in tables and filtered at list time; direct selector writes still depend on regulator core validation.
- Power-bus writes have a timeout and can fail if the bus remains busy.
- Several core rails are forced always-on by driver policy; board data cannot relax that.

## Test and Build Signals
- Build requires TWL MFD support, OF, and the regulator framework.
- DT coverage should include TWL4030 and TWL5030 VAUX2 variants because they use different voltage tables.
- Runtime tests should exercise enable, disable, normal/standby mode switching, and SMPS voltage programming.
- Boot tests on OMAP boards should confirm always-on rails and remap register writes do not break suspend/resume.
