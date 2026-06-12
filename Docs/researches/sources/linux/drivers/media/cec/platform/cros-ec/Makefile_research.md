# Research: sources/linux/drivers/media/cec/platform/cros-ec/Makefile

## Purpose
This Makefile builds the ChromeOS Embedded Controller CEC platform driver.

## Important APIs/Data Structures
It maps `CONFIG_CEC_CROS_EC` to `cros-ec-cec.o`.

## Control Flow
kbuild compiles the ChromeOS EC CEC implementation only when the `CEC_CROS_EC` Kconfig symbol is selected.

## Dependencies
The file depends on `CONFIG_CEC_CROS_EC`, which requires ChromeOS EC support and selects CEC core, notifier, and EC protocol support.

## Integration Points
It is reached through the CEC platform parent Makefile and produces the object that registers CEC adapters for EC-reported HDMI CEC ports.

## Risks
The object list must remain synchronized with platform Kconfig. Renaming the driver source without updating this file would make the Kconfig option ineffective.

## Test/Build Signals
Selecting `CEC_CROS_EC` should compile `cros-ec-cec.o`; disabling it should omit the driver.
