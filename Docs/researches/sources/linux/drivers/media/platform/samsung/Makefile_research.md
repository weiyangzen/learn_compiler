# Research: sources/linux/drivers/media/platform/samsung/Makefile

## Purpose

This Makefile enters all Samsung media platform driver subdirectories. It delegates actual object selection to each child Makefile while ensuring the Samsung media subtree is visited during kernel builds.

## Important APIs/Data Structures

- `obj-y += exynos-gsc/` and the other `obj-y` subdirectory lines force kbuild to descend into each child directory.
- Child Makefiles perform config-gated object selection, such as `obj-$(CONFIG_VIDEO_SAMSUNG_EXYNOS_GSC) += exynos-gsc.o`.

## Control Flow

When kbuild reaches `drivers/media/platform/samsung`, it descends into every listed subdirectory. A child directory then decides whether to build objects based on its own Kconfig symbols.

## Dependencies

This file depends on the kbuild directory traversal model and on each listed subdirectory containing a valid Makefile. It pairs with `drivers/media/platform/samsung/Kconfig`, which exposes the matching configuration symbols.

## Integration Points

The G-Scaler integration point is `obj-y += exynos-gsc/`, which allows `exynos-gsc/Makefile` to build `exynos-gsc.o` when `CONFIG_VIDEO_SAMSUNG_EXYNOS_GSC` is enabled.

## Risks

If a directory is listed here but its Makefile or sources are removed, builds fail. If a Kconfig source exists but the Makefile omits the directory, users can select a driver that never builds.

## Test/Build Signals

Build signals are straightforward: enabling any Samsung media config should cause kbuild to enter the corresponding subdirectory. For this subset, `CONFIG_VIDEO_SAMSUNG_EXYNOS_GSC` should produce the linked `exynos-gsc.o` module or built-in object.
