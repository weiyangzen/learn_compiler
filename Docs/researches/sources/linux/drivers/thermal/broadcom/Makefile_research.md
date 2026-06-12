# Research: sources/linux/drivers/thermal/broadcom/Makefile

## Purpose
This Makefile maps Broadcom thermal Kconfig symbols to the concrete driver objects built into the kernel or modules.

## Important APIs/Data Structures
The key build variables are `obj-$(CONFIG_BCM2711_THERMAL)`, `obj-$(CONFIG_BCM2835_THERMAL)`, `obj-$(CONFIG_BRCMSTB_THERMAL)`, `obj-$(CONFIG_BCM_NS_THERMAL)`, and `obj-$(CONFIG_BCM_SR_THERMAL)`. There are no runtime data structures in this file.

## Control Flow
Kbuild evaluates each `obj-*` assignment after configuration. Selected symbols add exactly one object: `bcm2711_thermal.o`, `bcm2835_thermal.o`, `brcmstb_thermal.o`, `ns-thermal.o`, or `sr-thermal.o`.

## Dependencies
Dependencies are expressed in the paired Kconfig file, not here. This file depends on Kbuild convention and the object names matching source filenames in the same directory.

## Integration Points
The parent thermal Makefile descends into the Broadcom directory, and this file contributes selected Broadcom thermal platform drivers to the thermal subsystem build.

## Risks
Renaming a source file or Kconfig symbol without updating this mapping will break builds or silently omit a driver. Object ordering is simple and has no cross-object dependency encoded here.

## Test/Build Signals
Signals are generated `.o` files for enabled symbols, no "No rule to make target" errors, and successful module or built-in linking for each Broadcom thermal config.
