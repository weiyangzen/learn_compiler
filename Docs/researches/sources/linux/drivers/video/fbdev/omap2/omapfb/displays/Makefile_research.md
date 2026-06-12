# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/displays/Makefile

## Purpose
This Makefile maps OMAP2 OMAPFB display-driver Kconfig symbols to panel, connector, and encoder object files.

## Important APIs/Data Structures
Each `obj-$(CONFIG_...) += ...o` line maps one driver symbol to one object: OPA362, TFP410, TPD12S015, DVI, HDMI, analog TV, generic DPI, DSI command mode, Sony ACX565AKM, LG.Philips LB035Q02, Sharp LS037V7DW01, TPO TD028TTEC1, TPO TD043MTEA1, and NEC NL8048HL11.

## Control Flow
There is no runtime control flow. Kbuild compiles objects only when the matching Kconfig symbol is enabled as built-in or module.

## Dependencies
The file depends on `displays/Kconfig` for valid symbol selection and on each C source file for module/platform/SPI driver registration.

## Integration Points
The connector, encoder, and panel reports in this work item correspond to object rules in this file. The resulting modules register OMAPDSS displays or outputs consumed by the OMAP2 fbdev stack.

## Risks
If a Kconfig symbol references an object whose source is absent or not maintained, builds fail. Conversely, a source file not listed here is unreachable from normal Kbuild. Compile-test builds should exercise as many object rules as dependencies allow.

## Test/Build Signals
Selecting each display symbol should produce its matching `.o` file. Module builds should create loadable modules named from the source/object basenames.
