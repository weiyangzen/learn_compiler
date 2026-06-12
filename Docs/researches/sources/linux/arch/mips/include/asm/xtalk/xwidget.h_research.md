# Research: sources/linux/arch/mips/include/asm/xtalk/xwidget.h

## Purpose
Describes XWidget hardware registers, identification fields, and software-side widget metadata structures. It is the typed MMIO and identity contract for devices hanging off the XTalk fabric.

## Important APIs/Data Structures
Key structs: `struct widget_ident`, `struct widget_cfg`, `struct xwidget_info_s`, `struct xwidget_hwid_s`. Key typedefs: `widgetreg_t`, `xwidget_info_t`. Prominent macros/constants: `WIDGET_ID`, `WIDGET_STATUS`, `WIDGET_ERR_UPPER_ADDR`, `WIDGET_ERR_LOWER_ADDR`, `WIDGET_CONTROL`, `WIDGET_REQ_TIMEOUT`, `WIDGET_INTDEST_UPPER_ADDR`, `WIDGET_INTDEST_LOWER_ADDR`, `WIDGET_ERR_CMD_WORD`, `WIDGET_LLP_CFG`, `WIDGET_TFLUSH`, `WIDGET_REV_NUM`.

## Control Flow
Mostly declarative, but the register-offset and field-extraction macros drive runtime probing, configuration, and diagnostics.

## Dependencies
Direct dependencies: `linux/types.h`, `asm/xtalk/xtalk.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by SGI/XTalk fabric code, widget discovery, and device drivers that need hardware IDs or widget register access.

## Risks
Large MMIO surface and heavy use of packed bitfields make layout mistakes costly and hard to diagnose.

## Test/Build Signals
The header is comparatively large at about 279 lines, which usually means broad config and ABI coverage rather than a single narrow helper. The file is mostly declarative and is centered on exported types rather than callable code paths.
