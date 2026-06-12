# Research: sources/linux/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_crtc.c

## Purpose
`fsl_dcu_drm_crtc.c` implements the DRM CRTC for the Freescale DCU display controller. It manages atomic enable/disable/flush, mode timing programming, vblank interrupt masking, and CRTC creation with a primary plane.

## Important APIs and Data Structures
- `fsl_dcu_drm_crtc_create()` initializes DCU planes, creates the primary plane, registers a DRM CRTC with helper callbacks, and attaches CRTC helper funcs.
- `fsl_dcu_drm_crtc_helper_funcs` provides atomic enable, disable, flush, and `mode_set_nofb`.
- `fsl_dcu_drm_crtc_funcs` provides atomic state helpers, cleanup, page flip, set config, reset, and vblank enable/disable.
- The implementation uses `struct fsl_dcu_drm_device` for regmap, pixel clock, connector, DRM device, and CRTC storage.

## Control Flow
Atomic enable prepares the pixel clock, sets DCU normal mode, triggers a register update, and turns vblank on. Atomic disable disables planes on the old CRTC state, turns vblank off, switches DCU mode off, triggers an update, and disables the pixel clock. Atomic flush writes `DCU_UPDATE_MODE_READREG` and arms or sends a pending vblank event under the DRM event lock. `mode_set_nofb` sets pixel clock rate, converts the DRM mode to `struct videomode`, computes sync polarity from bus flags and mode flags, and writes horizontal/vertical timing, display size, background, mode, and threshold registers.

## Dependencies
The file depends on DRM atomic helpers, DRM CRTC/probe/vblank APIs, regmap, clock framework, `video/videomode.h`, and local FSL DCU driver/plane/register definitions from `fsl_dcu_drm_drv.h` and `fsl_dcu_drm_plane.h`.

## Integration Points
`fsl_dcu_drm_crtc_create()` is called by the FSL DCU KMS setup path. The CRTC uses the local connector's bus flags for pixel-clock polarity and relies on the plane code to create and program scanout layers. Vblank functions manipulate `DCU_INT_MASK_VBLANK`, tying DRM vblank events to the DCU interrupt path elsewhere in the driver.

## Risks
Return values from clock prepare/enable, clock rate changes, and regmap writes are mostly ignored, so hardware setup failures may surface later as blank output. Atomic flush sends a vblank event immediately if `drm_crtc_vblank_get()` fails, which is standard but can mask interrupt problems. Polarity defaults assume displays sample on rising edge unless bus flags say otherwise.

## Test and Build Signals
Build with `CONFIG_DRM_FSL_DCU`. Runtime validation should cover modeset timing registers, pixel clock rate, sync polarity, atomic page flip events, vblank IRQ masking/unmasking, enable/disable clock sequencing, and primary plane creation failure handling.
