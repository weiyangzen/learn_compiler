# Research: sources/linux/arch/arm/boot/dts/axis/Makefile

## Purpose
Lists the DTB built for Axis ARTPEC6 development hardware.

## Important APIs/Data Structures
Uses `dtb-$(CONFIG_MACH_ARTPEC6)` to add `artpec6-devboard.dtb`, and repeats the same assignment twice.

## Control Flow
When `CONFIG_MACH_ARTPEC6` is enabled, the board DTB enters the target set. The duplicate line simply appends the same name again.

## Dependencies
Depends on the ARTPEC6 board DTS and the generic ARM DTS build flow.

## Integration Points
This file is the Axis vendor hook under the ARM DTS tree. Its simplicity reflects a narrow supported board set but still follows the same `dtb-*` manifest pattern as larger vendors.

## Risks
The duplicate entry is the main local issue. It usually does not break builds, but it is a sign the manifest may have been edited without cleanup and could hide future omissions.

## Test/Build Signals
A successful build should still produce `artpec6-devboard.dtb`. Source inspection or verbose make diagnostics are needed to notice the duplication itself.
