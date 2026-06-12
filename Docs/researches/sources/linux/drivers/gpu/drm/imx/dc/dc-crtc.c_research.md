# Research: sources/linux/drivers/gpu/drm/imx/dc/dc-crtc.c

## Purpose
This file implements i.MX8 DC DRM CRTC behavior, including mode validation, atomic enable/disable/flush, vblank handling, IRQ completion waits, and scanout position reporting.

## Important APIs/Data Structures
- `struct dc_crtc` from `dc-kms.h` wraps `drm_crtc` and stores display/pixel engine block pointers, IRQs, completions, and pending vblank event.
- `dc_crtc_init()` creates the primary plane and DRM CRTC.
- `dc_crtc_post_init()` requests CRTC-related IRQs.
- DRM CRTC funcs and helper funcs implement atomic and vblank callbacks.

## Control Flow
Atomic enable powers display engine runtime PM, programs frame generator timing, configures constant frame and external destination paths, enables clocks, triggers shadow loads, waits for completion IRQs, and starts the frame generator. Atomic flush triggers content external destination shadow loading for plane updates and queues vblank events. Atomic disable stops the frame generator, waits for sequence completion, drops pixel/display engine runtime PM references, and sends pending events. IRQ handlers complete waits and handle vblank/event delivery.

## Dependencies
- DRM atomic, vblank, CRTC, mode, and event helpers.
- Linux completions, interrupts, PM runtime, spinlocks, and device-enter guards.
- DC sub-block helpers from `dc-de.h`, `dc-pe.h`, and `dc-kms.h`.

## Integration Points
- `dc_kms_init()` calls this for each display output.
- `dc_plane.c` programs content stream planes that are flushed here.
- Frame generator, constant frame, external destination, and pixel engine resources are wired during component post-bind.

## Risks
- Completion waits have one-second timeouts but only log errors, so hardware state may continue after failed shadow loads.
- IRQ enable/disable sequencing is tightly coupled to atomic state transitions.
- Runtime PM get failures are logged but do not always abort subsequent hardware programming.
- The code depends on all post-bound subdevice pointers being valid for each display.

## Test/Build Signals
- Build validates DRM helper callback signatures.
- Runtime signals include IRQ request failures, mode clock rejection, completion timeout logs, and vblank event behavior.
