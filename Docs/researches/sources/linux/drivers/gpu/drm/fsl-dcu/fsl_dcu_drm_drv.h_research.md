# Research: sources/linux/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_drv.h

## Purpose
This header centralizes Freescale DCU register offsets, bit definitions, pixel-format encodings, SoC configuration, and the driver-private state shared by the fsl-dcu DRM files.

## Important APIs/Data Structures
`struct fsl_dcu_soc_data` describes SoC name, total layer count, maximum supported layers, and the number of control-descriptor registers per layer. `struct fsl_dcu_drm_device` is the core private object carrying the Linux device, OF node, regmap, clocks, TCON pointer, DRM device, embedded CRTC/encoder/connector, and SoC data. The header exports `fsl_dcu_drm_modeset_init()`.

## Control Flow
There is no executable control flow here. The macros are consumed by CRTC, plane, output, and driver code when programming display timing, sync polarity, interrupt state, layer descriptors, pixel clock divider, and LS1021A syscon pixel clock enable.

## Dependencies
It includes DRM encoder definitions and local headers for CRTC, output, and plane declarations. It relies on Linux bit helpers for register bit definitions via included local headers and compilation context.

## Integration Points
The `DCU_CTRLDESCLN(layer, reg)` macro is the shared address calculation for layer descriptor writes in the plane code. `DCU_INT_STATUS`, `DCU_INT_MASK`, and related bits are used by the IRQ path. `SCFG_PIXCLKCR` definitions tie the DCU driver to the LS1021A system configuration regmap.

## Risks
Register definitions are raw hardware ABI. Incorrect shifts or SoC layer register counts can corrupt unrelated DCU state. `struct fsl_dcu_drm_device` embeds DRM objects, so lifetime and cleanup order matter. The `irq_lock` field is declared but not used by the listed files, which can mislead future work into assuming register access is serialized.

## Test/Build Signals
Compile-time validation comes from all fsl-dcu objects including this header. Runtime validation is indirect: correct modes, layer updates, vblank IRQs, and pixel clock behavior indicate that the register constants match the hardware.
