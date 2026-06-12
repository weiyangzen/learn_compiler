# Research: sources/linux/arch/arm/mach-versatile/integrator-cm.h

## Purpose
- Contains ARM machine support logic for `integrator-cm.h` within `sources/linux/arch/arm/mach-versatile`.
- It is declarative rather than imperative: the file defines interfaces and constants that sibling implementation files rely on.

## Important APIs/Data Structures
- Key C-visible routines are `cm_get, cm_control, cm_init, cm_clear_irqs`.
- Important structures or typed globals include `device_node`.
- Important constants/macros include `CM_CTRL_LED, CM_CTRL_nMBDET, CM_CTRL_REMAP, CM_CTRL_HIGHVECTORS, CM_CTRL_BIGENDIAN, CM_CTRL_FASTBUS, CM_CTRL_SYNC, CM_CTRL_LCDBIASEN, and 14 more`.

## Control Flow
- Headers do not execute directly; their control effect is through preprocessor guards and through the declarations they make available to including translation units.
- Consumers typically include this header before calling `cm_get, cm_control, cm_init, cm_clear_irqs` or using `CM_CTRL_LED, CM_CTRL_nMBDET, CM_CTRL_REMAP, CM_CTRL_HIGHVECTORS, CM_CTRL_BIGENDIAN, and 17 more`.

## Dependencies
- No direct evidence was extracted from the file for this section.

## Integration Points
- Within the scoped file set, sibling users include `sources/linux/arch/arm/mach-versatile/integrator.c, sources/linux/arch/arm/mach-versatile/integrator_ap.c, sources/linux/arch/arm/mach-versatile/integrator_cp.c`, which means this header is part of the shared contract inside this machine directory.
- It integrates by exporting `cm_get, cm_control, cm_init, cm_clear_irqs` to the sibling C or assembly files.

## Risks
- These declarations are a shared ABI inside the directory, so changing a macro layout or prototype signature can desynchronize multiple C and assembly files at once.

## Test/Build Signals
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.
