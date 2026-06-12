# Research: sources/linux/arch/arm/Kbuild

## Purpose
This file is the high-level Kbuild entry point for ARM architecture subdirectories. It decides which ARM subsystems are built and makes the `boot/` subtree available for cleaning and artifact targets.

## Important APIs/data structures
- `obj-$(CONFIG_FPE_NWFPE)`, `obj-$(CONFIG_FPE_FASTFPE)`, `obj-$(CONFIG_VFP)`, `obj-$(CONFIG_XEN)`, and `obj-$(CONFIG_VDSO)` gate optional architecture subdirectories.
- `obj-y += kernel/ mm/ common/ probes/ net/ crypto/` defines the always-built ARM core areas.
- `subdir- += boot` marks the boot subtree for cleaning/traversal support.

## Control flow
- Kbuild evaluates config symbols and conditionally descends into optional ARM subtrees.
- Core architecture directories are always included once ARM is selected.
- The `boot` subtree is not added via `obj-y`; it is treated specially for boot image generation and cleanup.

## Dependencies
- Depends on config symbols defined in ARM Kconfig files and elsewhere in the kernel.
- Feeds into the top-level kernel build system, which includes this file after selecting `ARCH=arm`.

## Integration points
- Serves as the link between architecture configuration and actual source-tree traversal.
- Hands off boot-image construction to `arch/arm/boot/Makefile` rather than compiling it as normal code.

## Risks
- The file is structurally small but central; incorrect directory gating here would silently drop major ARM subsystems from the build.

## Test/build signals
- Build success is reflected by the expected ARM subdirectories being entered and corresponding objects appearing in the final image.
- The presence of `boot` in `subdir-` supports artifact cleanup even though it is not part of `obj-y`.
