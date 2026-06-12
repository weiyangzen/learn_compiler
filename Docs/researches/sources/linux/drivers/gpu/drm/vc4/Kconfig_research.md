# Research: sources/linux/drivers/gpu/drm/vc4/Kconfig

## Purpose
Defines VC4 DRM driver configuration options, including the main driver, HDMI CEC support, and KUnit tests.

## Important APIs/Data Structures
- `config DRM_VC4` is the main tristate option for Broadcom VC4 graphics.
- `config DRM_VC4_HDMI_CEC` enables CEC support for VC4 HDMI.
- `config DRM_VC4_KUNIT_TEST` builds VC4 KUnit tests when KUnit is available.

## Control Flow
- Enabling the main option selects DRM, display, HDMI, audio, DMA GEM, panel bridge, MIPI DSI, and audio codec helpers needed by the driver.
- Enabling test config adds mock/test objects through the Makefile.

## Dependencies
- Depends on Broadcom architecture or compile testing, Raspberry Pi firmware constraints, DRM, sound, clocks, and PM.

## Integration Points
- Controls compilation of the VC4 driver object list and test helpers.

## Risks
- Kconfig dependency mismatches can make compile-test or firmware module combinations invalid.

## Test/Build Signals
- Build signals are `CONFIG_DRM_VC4` and optional `CONFIG_DRM_VC4_KUNIT_TEST` producing the expected VC4 objects.
