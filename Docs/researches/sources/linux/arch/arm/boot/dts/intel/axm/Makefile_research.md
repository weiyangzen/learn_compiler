# Research: sources/linux/arch/arm/boot/dts/intel/axm/Makefile

## Purpose
Lists the DTB target for Intel Axxia ARM platforms.

## Important APIs/Data Structures
Uses `dtb-$(CONFIG_ARCH_AXXIA)` to add `axm5516-amarillo.dtb`, with the assignment duplicated.

## Control Flow
Kbuild includes the target whenever `CONFIG_ARCH_AXXIA` is enabled; the duplicate line repeats the target name in the variable accumulation.

## Dependencies
Depends on the Amarillo DTS source and generic ARM DTB rules.

## Integration Points
This makefile is one leaf under the Intel ARM DTS dispatcher and contributes the Axxia board coverage for that vendor branch.

## Risks
The duplicate target entry is a maintenance smell. Since only one board is listed, any name drift or omitted successor board immediately leaves the subtree stale.

## Test/Build Signals
A correct build produces `axm5516-amarillo.dtb` when Axxia support is enabled. The repeated assignment itself is noticeable mainly during source review.
