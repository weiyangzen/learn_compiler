# Research: sources/linux/drivers/mmc/Makefile

## Purpose
Connects the top-level MMC Kconfig selection to kbuild directory traversal. It decides when to build the core subsystem and when to visit host-controller drivers.

## Important APIs/Data Structures
- `obj-$(CONFIG_MMC) += core/` builds the MMC core directory as built-in or module according to `CONFIG_MMC`.
- `obj-$(subst m,y,$(CONFIG_MMC)) += host/` makes kbuild visit host drivers whenever MMC is enabled, including when the core is modular.

## Control Flow
When `CONFIG_MMC` is `y`, both `core/` and `host/` are included as built-in traversal targets. When it is `m`, `core/` is built as module-capable content while `host/` is still traversed with an effective `y` so host-driver tristates can produce modules. When `CONFIG_MMC=n`, neither line contributes build targets.

## Dependencies
Depends on `CONFIG_MMC` from `drivers/mmc/Kconfig` and on the child Makefiles in `core/` and `host/`.

## Integration Points
This is the bridge between the global kernel build and the MMC subsystem. It ensures host-controller drivers can be considered even when the common MMC core is built as a module.

## Risks
The `subst m,y` pattern is important: changing it can prevent modular host drivers from being discovered when the core is modular. The file does not express ordering beyond directory traversal, so child Makefiles must handle object grouping correctly.

## Test/Build Signals
Expected build signals are traversal of `drivers/mmc/core` for `CONFIG_MMC=y/m`, traversal of `drivers/mmc/host` for enabled MMC, and no MMC directory output when `CONFIG_MMC=n`.
