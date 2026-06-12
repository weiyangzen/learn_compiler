# Research: sources/linux/drivers/staging/iio/Makefile

## Purpose
This Makefile descends into the staging IIO category subdirectories so their driver objects can be built according to Kconfig selections.

## Important APIs/Data Structures
It uses `obj-y +=` for `accel/`, `adc/`, `addac/`, `frequency/`, and `impedance-analyzer/`.

## Control Flow
During kbuild traversal of `drivers/staging/iio`, each listed subdirectory Makefile is visited unconditionally; individual driver object inclusion is controlled by the subdirectory Makefiles.

## Dependencies
It depends on kbuild directory traversal and the existence of the listed subdirectories.

## Integration Points
The file connects the top-level staging IIO directory to all listed driver categories.

## Risks
Unconditional descent is normal but means stale subdirectory names break builds. New categories require both this Makefile and top-level Kconfig updates to be visible and buildable.

## Test/Build Signals
Build signals are kbuild entering all five subdirectories and only selected driver objects being compiled from their local Makefiles.
