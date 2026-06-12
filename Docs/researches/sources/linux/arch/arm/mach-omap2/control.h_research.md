# Research: sources/linux/arch/arm/mach-omap2/control.h

## Purpose
This header is the central register-definition and API header for the OMAP control module. It publishes address macros, register offsets, bitfield definitions, and access prototypes spanning OMAP2, OMAP3, OMAP4, OMAP5, DRA7, AM33xx, and TI81xx control blocks.

## Important APIs/Data Structures
Important APIs are the accessor prototypes `omap_ctrl_readb()`, `omap_ctrl_readw()`, `omap_ctrl_readl()`, `omap_ctrl_writeb()`, `omap_ctrl_writew()`, and `omap_ctrl_writel()`, plus OMAP3-specific helpers such as `omap3_control_save_context()`, `omap3_control_restore_context()`, and `omap3_ctrl_init()`. The header also defines a very large macro surface for control-module base address translation, register offsets like `OMAP2_CONTROL_SYSCONFIG`, `OMAP4_CTRL_MODULE_PAD_CORE_CONTROL_DSIPHY`, and `AM33XX_CONTROL_USB_CTRL0_OFFSET`, and many bitfields such as `OMAP4_DSI1_LANEENABLE_MASK` or `OMAP3_IVA2_BOOTMOD_MASK`.

## Control Flow
There is no implementation here. The header exists to standardize register naming and declare the functions implemented in `control.c`.

## Dependencies
It depends on the wider OMAP address-mapping environment and on compile-time config selection. In non-supporting builds it falls back to stub macros that return zero or warn on writes.

## Integration Points
`control.c` implements the accessors and context helpers declared here. `display.c` uses OMAP4 DSI and camera-related bitfield definitions. Other platform files depend on this header whenever they need control-module register definitions or low-level access APIs.

## Risks
This is a very broad compatibility header. The main risk is accidental misuse of a register definition from the wrong SoC family because many names coexist in one file. The stub macros at the bottom also mean some call sites compile even when real control access is unavailable, which can hide configuration problems.

## Test/Build Signals
Build success across multiple SoC targets is the main signal. Runtime confidence comes indirectly from correct control-module access in files like `control.c` and `display.c`.
