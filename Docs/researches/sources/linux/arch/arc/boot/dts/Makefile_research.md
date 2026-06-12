# Research: sources/linux/arch/arc/boot/dts/Makefile

## Purpose
Controls which ARC device-tree blobs are built for the boot flow.

## Important APIs/Data Structures
- `dtb-y	:= $(addsuffix .dtb, $(CONFIG_BUILTIN_DTB_NAME))`: build-system assignment that contributes to object selection, flags, or target generation.
- `dtb-	:= $(patsubst $(src)/%.dts,%.dtb, $(wildcard $(src)/*.dts))`: build-system assignment that contributes to object selection, flags, or target generation.
- `DTC_FLAGS_hsdk += --pad 20`: build-system assignment that contributes to object selection, flags, or target generation.

## Control Flow
`dtb-y` derives the selected DTB from `CONFIG_BUILTIN_DTB_NAME`, `dtb-` collects all DTS files for the `CONFIG_OF_ALL_DTBS` case, and `DTC_FLAGS_hsdk` adds a board-specific padding rule. The flow is entirely declarative Kbuild data.

## Dependencies
- Configuration coupling: `CONFIG_BUILTIN_DTB_NAME` and `CONFIG_OF_ALL_DTBS`.
- Build-system dependencies are expressed directly through Kbuild variables such as `dtb-y	:= $(addsuffix .dtb, $(CONFIG_BUILTIN_DTB_NAME))`, `dtb-	:= $(patsubst $(src)/%.dts,%.dtb, $(wildcard $(src)/*.dts))`, and `DTC_FLAGS_hsdk += --pad 20`.

## Integration Points
This file connects ARC platform configuration to the DTB artifacts consumed by the boot-image build.

## Risks
- Build metadata errors can exclude required objects or apply wrong flags without any source-level compiler error pointing at the real cause.
- Configuration-conditioned assignments make regressions easy to miss unless the affected build combinations are exercised explicitly.

## Test/Build Signals
- Build manifest data is explicit in assignments such as `dtb-y	:= $(addsuffix .dtb, $(CONFIG_BUILTIN_DTB_NAME))`, `dtb-	:= $(patsubst $(src)/%.dts,%.dtb, $(wildcard $(src)/*.dts))`, and `DTC_FLAGS_hsdk += --pad 20`.
- Compile-time variability is visible through `CONFIG_BUILTIN_DTB_NAME` and `CONFIG_OF_ALL_DTBS`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
