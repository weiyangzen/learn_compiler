# Research: sources/linux/drivers/gpu/drm/sti/sti_drv.h

## Purpose
`sti_drv.h` provides common private DRM state and platform-driver declarations for the STi display driver.

## Important APIs/Data Structures
`struct sti_private` stores the compositor pointer, shared plane z-order property pointer, and DRM device pointer. The header also declares external platform drivers for TVOUT, HQVDP, HDMI, HDA, DVO, VTG, and compositor.

## Control Flow
The header has no executable flow. It defines shared state allocated in `sti_drv.c` and consumed by compositor, CRTC, and plane paths.

## Dependencies
It includes Linux platform-device declarations and forward-declares DRM and compositor types.

## Integration Points
`sti_drv.c` allocates and installs `struct sti_private` as `drm_device.dev_private`. `sti_compositor.c` writes `compo`; `sti_crtc.c` reads it for vblank/VTG operations. The platform-driver externs populate the registration array in `sti_drv.c`.

## Risks
Global access through `dev_private` makes initialization order important. Code that reads `compo` before compositor bind would dereference an unset pointer. The plane z-order property field is declared but modern plane code uses DRM zpos helpers directly.

## Test/Build Signals
Compile signals are clean references to every external platform driver. Runtime signals are successful private allocation and `dev_private` availability to CRTC and component code after master bind.
