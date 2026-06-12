# Research: sources/linux/include/linux/soc/samsung/exynos-chipid.h

## Purpose
Defines Samsung Exynos chip ID, revision, package, lot, and auxiliary-information register offsets and bitfield masks.

## Important APIs/Data Structures
Macros cover product ID, revision masks/shifts, main Exynos ID mask, package ID, Exynos5422 IDS/speed-group/table fields, lot ID, auxiliary info, TMCB, ARM/KFC up/down fields, and related masks.

## Control Flow
There is no executable flow. The Exynos chipid driver reads these registers, extracts fields with masks/shifts, and exposes SoC/revision/binning data.

## Dependencies
Depends on Exynos chipid register layout and common bit operations in consumers.

## Integration Points
Samsung SoC identification, ASV/binning, thermal/OPP setup, and quirk selection use these definitions.

## Risks
Field meanings are SoC-specific; applying Exynos5422 masks to other IDs can produce invalid binning data. Register offsets must match the mapped chipid block.

## Test/Build Signals
Build signals are Exynos chipid users compiling. Runtime signals include correct product ID/revision extraction and expected speed/ASV bin values.
