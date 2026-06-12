# Research: sources/linux/tools/testing/selftests/gpio/gpio-sim.sh

## Purpose
Tests gpio-sim configfs interface, cdev-visible metadata, sysfs controls, hogged lines, and simulated GPIO functionality.

## Important APIs/Data Structures
Uses `/sys/kernel/config/gpio-sim`, helper binaries `gpio-chip-info`, `gpio-line-name`, and `gpio-mockup-cdev`, plus functions for chip/bank/line creation, labels, line counts, names, live toggling, cleanup, and sysfs pulls.

## Control Flow
Loads gpio-sim, verifies configfs, cleans old chips, then runs numbered cases for attributes, chip configuration, live-state immutability, invalid inputs, line hogging, sysfs pull/value controls, and cdev interaction.

## Dependencies
Requires root, gpio-sim module, mounted configfs, sysfs platform paths, and GPIO cdev helpers.

## Integration Points
GPIO `TEST_PROGS` entry and backend provider for aggregator tests.

## Risks
Heavy configfs mutation; cleanup assumes directory structure. Uses short sleeps when cdev output should propagate to sysfs-visible simulated values.

## Test/Build Signals
Ends with `GPIO gpio-sim test PASS`; `fail` exits `1`, `skip` exits `4`.
