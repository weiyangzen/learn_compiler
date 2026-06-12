# Research: sources/linux/drivers/gpu/drm/ingenic/ingenic-drm.h

## Purpose
`ingenic-drm.h` defines Ingenic LCD controller register offsets, bit masks, format/control fields, and the small private API shared between the core DRM driver and optional IPU support.

## Important APIs/Data Structures
The header lists register offsets such as `JZ_REG_LCD_CFG`, timing registers, DMA descriptor registers, OSD registers, and priority config. It defines bit fields for LCD configuration, control, descriptor commands, state IRQ bits, RGB ordering, OSD enable/alpha/format controls, IPU restart, plane XY/size fields, extended descriptor fields, and priority thresholds. It declares `ingenic_drm_plane_config()`, `ingenic_drm_plane_disable()`, `ingenic_drm_map_noncoherent()`, and extern `ingenic_ipu_driver_ptr`.

## Control Flow
The header has no executable flow. Its constants are consumed throughout `ingenic-drm-drv.c` to program mode timings, enable/disable controller state, configure planes, write DMA descriptors, handle vblank state, and set bus/RGB formats.

## Dependencies
It depends on kernel bit operations and basic types. It forward-declares `struct device`, DRM plane/state types, and `struct platform_driver` to keep the interface lightweight.

## Integration Points
The core driver uses these definitions for all regmap accesses. Optional IPU code can call the declared helper functions and register through `ingenic_ipu_driver_ptr` when `CONFIG_DRM_INGENIC_IPU` is enabled.

## Risks
Register masks are hardware contracts; mistakes in bit positions affect display timing, DMA, OSD, and interrupt behavior. The typo-like `JZ_LCD_CTRL_LSB_FISRT` name is part of local API and should be treated carefully if referenced. The shared helper declarations expose plane programming hooks that must stay synchronized with core plane semantics.

## Test/Build Signals
Compile-time validation comes from all referenced masks resolving in `ingenic-drm-drv.c` and optional IPU code. Runtime validation includes correct timing register programming, EOF IRQ detection, OSD plane enable/disable behavior, palette descriptor use, and bus format output modes.
