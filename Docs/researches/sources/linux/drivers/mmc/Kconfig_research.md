# Research: sources/linux/drivers/mmc/Kconfig

## Purpose
Defines the top-level kernel configuration menu for MMC, SD, and SDIO support. It gates the core and host-controller configuration trees behind the main `MMC` tristate.

## Important APIs/Data Structures
- `menuconfig MMC` is a tristate option labeled `MMC/SD/SDIO card support`.
- `depends on HAS_IOMEM` restricts the subsystem to platforms with I/O memory support.
- `source "drivers/mmc/core/Kconfig"` and `source "drivers/mmc/host/Kconfig"` include the subsystem's functional configuration areas only when `MMC` is enabled.

## Control Flow
Kconfig first evaluates whether `HAS_IOMEM` is available. If `MMC` is selected as built-in or module, the nested `if MMC` block exposes the core feature options and host-controller options. Disabling `MMC` hides those menus and prevents the build system from descending into the core tree.

## Dependencies
This file depends only on Kconfig infrastructure and the existence of the sourced core and host Kconfig files. It expresses the broad hardware capability dependency but leaves detailed feature dependencies to child Kconfig files.

## Integration Points
Feeds `CONFIG_MMC` to `drivers/mmc/Makefile`, where it controls building `core/` and host directories. It is also the user-facing menu entry for enabling card support before selecting individual host drivers.

## Risks
Because this is a broad gate, an incorrect dependency or prompt affects all MMC, SD, SDIO, block, crypto, test, pwrseq, and host-driver builds. The file does not select helper subsystems; child symbols and individual drivers must describe their own dependencies.

## Test/Build Signals
Menuconfig should show the MMC menu only with `HAS_IOMEM`. With `CONFIG_MMC=n`, no MMC core or host objects should build. With `CONFIG_MMC=y` or `m`, the child Kconfig symbols should become selectable and the top-level Makefile should enter the corresponding directories.
