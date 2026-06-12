# Research: sources/linux/arch/arm64/boot/dts/Makefile

## Purpose
This file is the ARM64 device-tree directory index. It does not declare boards directly; instead, it decides which vendor subdirectories the `dtbs` walk should descend into, making it the root fan-out point for architecture-wide DTS compilation.

## Important APIs/Data Structures
Its only real API is repeated `subdir-y += <vendor>` assignments. That list is the important data structure because it encodes the set of vendor namespaces whose local Makefiles can contribute `dtb-*` targets to the global ARM64 DTB build.

## Control Flow
When Kbuild processes `arch/arm64/boot/dts`, it reads this file and recursively enters each listed subdirectory. Each child Makefile can then append vendor-specific DTBs and overlays conditioned on its own Kconfig symbols. There is no procedural logic here; control flow is entirely expressed by recursion order.

## Dependencies
It depends on the generic DTC/Kbuild recursion machinery and on each named vendor subdirectory containing a valid Makefile. The tree shape itself is a dependency: removing or renaming a vendor directory without updating this file disconnects that vendor from the `dtbs` target.

## Integration Points
This file integrates the arm64 boot build with every vendor DTS namespace below it. Higher-level boot targets such as FIT images only see the merged DTB inventory because this index file first causes vendor manifests to be loaded.

## Risks
The risk is mostly omission risk rather than algorithmic risk. A missing `subdir-y` entry silently prevents an entire vendor family from participating in DTB builds, while stale entries can create hard failures when Kbuild recurses into directories that no longer exist.

## Test/Build Signals
Build signals are simple: `make ARCH=arm64 dtbs` should recurse into each listed vendor directory, and verbose logs should show the expected child paths. If a vendor's DTBs never appear, this directory index is one of the first files to inspect.
