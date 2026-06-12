# Research: sources/linux/drivers/media/platform/samsung/Kconfig

## Purpose

This Kconfig file is the top-level menu entry for Samsung media platform drivers. It groups Samsung-specific media IP blocks under a comment and sources the per-driver Kconfig fragments for Exynos G-Scaler, Exynos4 IS, S3C CAMIF, S5P G2D, S5P JPEG, and S5P MFC.

## Important APIs/Data Structures

- The file uses a `comment` entry to label the Samsung driver group.
- `source` directives import each subdirectory's Kconfig definitions.
- The GSC-related symbol introduced through this path is `VIDEO_SAMSUNG_EXYNOS_GSC`, defined in `exynos-gsc/Kconfig`.

## Control Flow

During kernel configuration, the media platform Kconfig includes this file, then each `source` directive makes the child driver symbols visible. No build objects are selected here directly; this file only exposes configuration choices.

## Dependencies

Dependencies are deferred to each sourced file. For this work item, the relevant child dependency set is in `exynos-gsc/Kconfig`, which gates G-Scaler on V4L2 mem2mem/video support and Exynos or compile-test builds.

## Integration Points

This file integrates the Samsung media subtree into the wider kernel media configuration hierarchy. It must stay in sync with `drivers/media/platform/samsung/Makefile`, where the corresponding subdirectories are entered for compilation.

## Risks

Removing or renaming a `source` line hides the child driver's config symbol even if its Makefile still exists. Adding a new Samsung media driver requires both this file and the top-level Samsung Makefile to be updated consistently.

## Test/Build Signals

Configuration signals include seeing "Samsung media platform drivers" and the G-Scaler option in menuconfig. Build signals include successful `CONFIG_VIDEO_SAMSUNG_EXYNOS_GSC=m/y` selection through the sourced child file.
