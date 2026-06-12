# Research: sources/linux/drivers/mfd/tps65911-comparator.c

## Purpose
This platform driver configures and exposes TPS65911 voltage comparator thresholds through read-only sysfs attributes.

## Important APIs/Data Structures
`struct comparator` defines name, register, maximum voltage, and voltage-selection table. `tps_comparators[]` describes COMP1 at `TPS65911_VMBCH` and COMP2 at `TPS65911_VMBCH2`. `COMP_VSEL_TABLE[]` maps register selector values to millivolt thresholds. Sysfs attributes are `comp1_threshold` and `comp2_threshold`.

## Control Flow
Probe obtains the parent `struct tps65910` through `dev_get_drvdata(pdev->dev.parent)`, reads board comparator thresholds from `struct tps65910_board`, writes both comparator registers through `comp_threshold_set()`, then creates the two sysfs files. The show callback identifies the attribute name, reads the corresponding comparator register, decodes the selector, and prints the voltage. Remove deletes the sysfs files.

## Dependencies
The driver depends on platform devices, sysfs device attributes, regmap access through the TPS65910 parent, and board data from `linux/mfd/tps65910.h`.

## Integration Points
It is intended as a child/companion platform driver for the TPS65911 path in the TPS65910 family. It assumes parent driver data is a `struct tps65910` and that platform data contains `vmbch_threshold` and `vmbch2_threshold`.

## Risks
Probe does not check that platform data exists before dereferencing it. `comp_threshold_set()` walks the selection table without an explicit array bound, relying on `uV_max` and table contents. Sysfs files are read-only, so runtime threshold changes are not supported through the exposed attributes.

## Test/Build Signals
Signals include successful platform probe after TPS65910 parent setup, correct comparator register writes from board thresholds, readable sysfs threshold attributes, and clean file removal on driver unbind.
