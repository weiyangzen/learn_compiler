# Research: sources/linux/drivers/gpu/drm/tilcdc/tilcdc_drv.h

## Purpose
Defines tilcdc private driver state, defaults, wrappers for plane/encoder objects, conversion helpers, and cross-file function prototypes.

## Important APIs/Data Structures
`struct tilcdc_drm_private` stores MMIO base, clock, revision, IRQ, embedded DRM device, mode limits, FIFO threshold, supported formats, optional cpufreq notifier, workqueue, CRTC, encoder, connector, and IRQ-enabled flag. `struct tilcdc_plane` and `struct tilcdc_encoder` wrap DRM base objects.

## Control Flow
No executable flow. Probe populates the private structure, and CRTC/plane/encoder/register files share it through `ddev_to_tilcdc_priv`.

## Dependencies
Includes cpufreq and IRQ return declarations plus DRM printing. Forward declarations keep the header lightweight.

## Integration Points
Included by all tilcdc source files in this subset. It defines the cross-module API between driver, CRTC, plane, encoder, and register helpers.

## Risks
The embedded DRM device layout is assumed by `ddev_to_tilcdc_priv`. Defaults are hardware-policy decisions used when device tree lacks limits.

## Test/Build Signals
Build catches structure field and prototype drift. Runtime signs are coherent private state across probe, CRTC setup, IRQs, and plane updates.
