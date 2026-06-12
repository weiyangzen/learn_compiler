# Research: sources/linux/arch/arm/boot/dts/Makefile

## Purpose
Top-level ARM DTS build manifest that delegates DTB production to vendor- or platform-specific subdirectories under `arch/arm/boot/dts`.

## Important APIs/Data Structures
Its primary build data structure is the repeated `subdir-y += <vendor>` list. Those Kbuild variables tell the ARM boot DTS build to descend only into the enumerated subtrees.

## Control Flow
The file has no imperative logic beyond ordered `subdir-y` accumulation. During Kbuild traversal, each listed subdirectory contributes its own `dtb-*` and `DTC_FLAGS_*` assignments, which collectively determine the final DTB target set.

## Dependencies
Depends on the standard Kbuild interpretation of `subdir-y`. The listed directories must exist and supply valid subordinate `Makefile`s for the build to recurse cleanly.

## Integration Points
This file is the fan-out point for ARM DT source compilation. The per-vendor makefiles in the requested work item hang under this manifest and inherit Kbuild’s DT build rules from the surrounding architecture build system.

## Risks
A missing or stale subdirectory entry silently drops a whole vendor tree from builds, while a broken subordinate makefile can fail the entire ARM DTS stage. The list also reflects architecture coverage, so drift between directory structure and manifest contents is a maintenance hazard.

## Test/Build Signals
Build success is visible when `make dtbs` recurses into the listed directories and emits their DTBs. Missing targets or recursion errors are the main signals that the manifest and subtree layout have diverged.
