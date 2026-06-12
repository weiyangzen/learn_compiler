# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/Makefile

## Purpose
The Makefile builds the Samsung S5P MFC driver as one composite kernel object when `CONFIG_VIDEO_SAMSUNG_S5P_MFC` is enabled.

## Important APIs/Data Structures
The main build variable is `obj-$(CONFIG_VIDEO_SAMSUNG_S5P_MFC) += s5p-mfc.o`. The `s5p-mfc-y` object list pulls together core platform/IRQ code (`s5p_mfc.o`, `s5p_mfc_intr.o`), decode and encode frontends, firmware/control/power helpers, operation backends for v5 and v6+ hardware, and command backends for v5 and v6+ firmware protocols.

## Control Flow
Kbuild resolves the Kconfig symbol, then links all `s5p-mfc-y` members into `s5p-mfc.o`. Runtime dispatch among those members is performed by version-selected operation and command tables initialized from the core probe path.

## Dependencies
The Makefile depends on Kbuild's composite-object conventions and on all listed C files compiling under the same set of include paths. It implicitly relies on headers in the same directory, including the register headers and common MFC structures.

## Integration Points
It integrates Kconfig with actual compilation and determines which translation units provide symbols used by `s5p_mfc.c`, `s5p_mfc_dec.c`, `s5p_mfc_ctrl.c`, and command/operation setup code.

## Risks
Omitting a C file from `s5p-mfc-y` produces link-time failures or missing runtime callbacks; adding a file with unresolved optional dependencies can break all builds of the driver. The Makefile includes only v5/v6 operation and command files even though the register and variant data mention v7/v8/v10/v12; those later generations are therefore expected to be handled through v6-plus abstractions or shared operation code.

## Test/Build Signals
Primary signals are successful `M=drivers/media/platform/samsung/s5p-mfc` or full-kernel builds with the config as module and built-in. Linker errors around `get_*_ops`, `s5p_mfc_init_*`, or v5/v6 command symbols point directly back to this object list.
