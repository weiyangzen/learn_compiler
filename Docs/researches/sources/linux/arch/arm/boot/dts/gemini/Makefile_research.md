# Research: sources/linux/arch/arm/boot/dts/gemini/Makefile

## Purpose
Defines DTB targets for Cortina/Gemini ARM NAS/router boards.

## Important APIs/Data Structures
Uses one `dtb-$(CONFIG_ARCH_GEMINI)` list containing ten board-specific DTBs.

## Control Flow
When `CONFIG_ARCH_GEMINI` is selected, Kbuild adds the full list of Gemini board DTBs to the build plan.

## Dependencies
Depends on the matching `.dts` files in the Gemini subtree and on the generic ARM DT build rules.

## Integration Points
This file is the entire Gemini subtree manifest, mapping the architecture symbol directly to a compact set of storage and networking board descriptions.

## Risks
As with any flat manifest, the key risks are stale filenames and incomplete board coverage. Because the set is board-oriented rather than SoC-subdivided, large changes may become hard to organize over time.

## Test/Build Signals
The expected outputs are the listed `gemini-*` DTBs whenever `CONFIG_ARCH_GEMINI=y`. Missing source files or DTS syntax problems surface as normal DTB build failures.
