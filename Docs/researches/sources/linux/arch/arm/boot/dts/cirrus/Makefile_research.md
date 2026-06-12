# Research: sources/linux/arch/arm/boot/dts/cirrus/Makefile

## Purpose
Lists DTBs for Cirrus Logic CLPS711X and EP93xx-based ARM boards.

## Important APIs/Data Structures
Uses `dtb-$(CONFIG_ARCH_CLPS711X)` for `ep7211-edb7211.dtb` and `dtb-$(CONFIG_ARCH_EP93XX)` for several EP93xx boards. The CLPS711X line is duplicated, while the EP93xx block is unique.

## Control Flow
Kbuild conditionally includes either family’s targets based on the matching architecture symbol. This allows one vendor subtree to cover two unrelated but historically linked ARM platform families.

## Dependencies
Depends on the CLPS711X and EP93xx board DTS files and on the corresponding Kconfig symbols. The EP93xx branch also conceptually aligns with decompressor-specific board handling in `misc-ep93xx.h`, though build and runtime paths are separate.

## Integration Points
The makefile integrates Cirrus-derived board descriptions into the ARM DT build, and its EP93xx entries complement the runtime platform quirks handled during decompression for that SoC family.

## Risks
The duplicate CLPS711X assignment is a maintenance smell. Because the subtree mixes two architecture symbols, refactoring one family can accidentally leave the other stale if edits are not careful.

## Test/Build Signals
Build output should include the CLPS711X and/or EP93xx DTBs when their configs are enabled. Any DTC failure points to board source issues, while static review reveals the duplicated manifest entry.
