# Research: sources/linux/drivers/gpu/drm/armada/armada_overlay.c

## Purpose
`armada_overlay.c` implements the Armada overlay plane, including atomic updates, legacy update translation, color-key properties, brightness/contrast/saturation controls, and YUV color-space configuration.

## Important APIs/Data Structures
- `struct armada_overlay_state` extends `armada_plane_state` with color-key register images, enable bits, brightness, contrast, and saturation.
- Helpers compute `LCD_SPU_CONTRAST`, `LCD_SPU_SATURATION`, and CSC register bits from DRM color encoding.
- Property handlers support `colorkey`, min/max/value/alpha variants, `colorkey_mode`, `brightness`, `contrast`, and `saturation`.
- `armada_overlay_plane_create()` creates properties, initializes a universal overlay plane, attaches defaults, and enables DRM color properties.

## Control Flow
The legacy `update_plane` path builds an atomic state and performs a nonblocking commit. Atomic update programs DMA plane dimensions, Y/U/V field addresses, pitches, format modifiers, smoothing, CBSH, CSC, color-key registers, alpha/mode bits, and optional advanced-register enable bits. Disable clears `CFG_DMA_ENA` and powers down YUV FIFOs.

## Dependencies
It depends on DRM atomic/UAPI helpers, Armada framebuffer/GEM helpers, `armada_hw.h`, shared plane state from `armada_plane.h`, and trace events from `armada_trace.h`.

## Integration Points
It plugs into DRM universal-plane initialization and CRTC register queuing. Color-key properties are stored on `struct armada_private` so they are shared device-wide.

## Risks
Packed YUV source-x alignment can require UV-swap toggling. The file notes overlay interlace as a FIXME. Color-key get/set conversions pack RGB component ranges into three hardware registers, which is easy to regress.

## Test/Build Signals
Test overlay creation, legacy and atomic updates, RGB/YUV formats, source panning by odd pixels, color-key modes, brightness/contrast/saturation changes, BT.601/BT.709 selection, and disable paths.
