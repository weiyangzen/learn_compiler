# Research: sources/linux/arch/arm/boot/dts/calxeda/Makefile

## Purpose
Publishes DTB targets for Calxeda Highbank-class server platforms.

## Important APIs/Data Structures
Uses `dtb-$(CONFIG_ARCH_HIGHBANK)` to list `highbank.dtb` and `ecx-2000.dtb`, with the same two-target block duplicated.

## Control Flow
Under `CONFIG_ARCH_HIGHBANK`, Kbuild appends both server DTBs. The duplicated assignment repeats the same target pair in the variable expansion.

## Dependencies
Depends on the Calxeda board DTS files and the standard ARM DTB rules.

## Integration Points
This manifest is the server-platform slice for Calxeda hardware inside the ARM DTS hierarchy. It exposes how even server-oriented subtrees use the same simple `dtb-*` pattern as embedded vendors.

## Risks
Again, the duplication is mostly a cleanup issue, but duplicated manifests can make auditing target sets less reliable. Missing additions for future boards would be easy to overlook in a file this small.

## Test/Build Signals
When enabled, the build should emit `highbank.dtb` and `ecx-2000.dtb`. Duplicate source entries do not usually change the final artifact set but are visible in the makefile itself.
