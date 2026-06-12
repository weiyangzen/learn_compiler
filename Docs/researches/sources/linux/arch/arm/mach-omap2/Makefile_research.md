# Research: sources/linux/arch/arm/mach-omap2/Makefile

## Purpose
Describes how mach-omap2 objects are built, grouped, and conditionally included for different OMAP/AM/DRA families and optional subsystems.

## Important APIs/data structures
- `obj-*` assignments for shared code, PM/restart files, PRCM/powerdomain/clockdomain frameworks, board files, and SRAM code.
- Group variables such as `hwmod-common`, `clock-common`, `secure-common`, `omap-4-5-common`, and `powerdomain-common`.
- Custom generated-header rule for `pm-asm-offsets.h`.

## Control flow
At build time the Makefile maps Kconfig symbols to compilation units. It selects restart implementations (`am33xx-restart.o`, `omap2-restart.o`, etc.), the clockdomain core plus SoC-specific data tables, the OMAP2 clock helpers (`clkt2xxx_*`), and board files like `board-generic.o` and `board-n8x0.o`. It also generates PM assembly offsets for sleep objects.

## Dependencies
Consumes symbols defined in `Kconfig` and standard kernel build infrastructure. The specific files listed in the work item are tied together here through family-specific `obj-*` rules.

## Integration points
This file is the build integration point for all mach-omap2 implementation files in the subset. It reveals which source files are mutually exclusive, shared across SoCs, or only reachable when certain PM/CPU-idle features are enabled.

## Risks
Build rules encode a lot of platform knowledge. If an object is misplaced under the wrong config symbol, the kernel may compile but miss required initialization at runtime. Generated-header dependencies for sleep code are another maintenance hotspot.

## Test/build signals
The Makefile itself defines build signals: expected object inclusion for chosen configs, successful generation of `pm-asm-offsets.h`, and clean linkage of SoC-specific restart/clockdomain code. There are no runtime logs here.
