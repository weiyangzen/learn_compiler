# Research: sources/linux/drivers/media/cec/Makefile

## Purpose
This Makefile descends into all CEC implementation families: framework core, I2C adapters, platform adapters, and USB adapters.

## Important APIs/Data Structures
The only build declaration is `obj-y += core/ i2c/ platform/ usb/`, relying on each subdirectory Makefile to gate actual objects by configuration.

## Control Flow
Whenever the parent media Makefile includes `cec/`, kbuild visits the four subdirectories. Actual compilation happens inside each child based on symbols such as `CEC_CORE`, `CEC_CH7322`, `CEC_GPIO`, and USB-specific CEC options.

## Dependencies
This file depends on kbuild recursion and child Makefiles for configuration filtering. It is reached from `drivers/media/Makefile` through `obj-$(CONFIG_CEC_CORE) += cec/`.

## Integration Points
It connects `CONFIG_CEC_CORE` to all CEC build families. The core directory builds the shared CEC framework, while adapter directories compile selected hardware drivers.

## Risks
Because the subdirectories are always traversed once `cec/` is entered, child Makefiles must keep all real objects correctly gated. Adding a new CEC family requires adding a subdirectory here and its Kconfig source elsewhere.

## Test/Build Signals
A CEC-enabled build should enter this directory and then compile only objects selected in child Makefiles. Toggling individual CEC adapter symbols should affect only the corresponding subdirectory objects.
