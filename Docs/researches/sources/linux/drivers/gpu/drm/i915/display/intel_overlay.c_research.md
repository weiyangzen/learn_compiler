# Research: sources/linux/drivers/gpu/drm/i915/display/intel_overlay.c

## Purpose
This file implements legacy Intel hardware overlay support and its userspace ioctls. It validates overlay image parameters, pins source buffers through the parent driver, programs overlay register memory, manages color key/gamma attributes, and turns the overlay on/off.

## Important APIs/Data Structures
Key local structures are `struct overlay_registers`, mirroring the overlay register block, and `struct intel_overlay`, tracking target CRTC, panel fitter scaling, color key, attributes, previous scaling, and mapped registers. Public APIs are `intel_overlay_setup()`, `intel_overlay_cleanup()`, `intel_overlay_available()`, `intel_overlay_reset()`, `intel_overlay_switch_off()`, `intel_overlay_put_image_ioctl()`, and `intel_overlay_attrs_ioctl()`.

## Control Flow
Setup allocates overlay state, obtains mapped registers through `intel_parent_overlay_setup()`, clears them, loads polyphase filter coefficients, and writes default attributes. `put_image` either switches off the overlay or finds the target CRTC and GEM object, locks modeset state, recovers pending overlay interrupts, validates CRTC/source/destination/scaling constraints, adjusts for panel fitter scaling, pins the buffer, writes source offsets/strides/scales/color key/command, and asks the parent interface to continue. Attribute ioctl either reads current attributes or validates and writes brightness, contrast, saturation, color key, and optional gamma registers.

## Dependencies
The file depends on DRM legacy overlay ioctl structs, GEM objects, Intel display registers, panel fitter registers, frontbuffer tracking, color register definitions, and `intel_parent` overlay/VMA callbacks.

## Integration Points
It bridges old userspace overlay ioctls to display hardware while delegating memory management and command submission to the parent driver interface.

## Risks
Risk centers on user-controlled dimensions, offsets, strides, and format flags; incorrect validation can overrun pinned buffers or hang old hardware. Locking and `pending_fb_pin` accounting must match every pin/unpin path. The overlay is incompatible with inactive/double-wide CRTCs and has special panel fitter behavior.

## Test/Build Signals
Requires platforms with `HAS_OVERLAY(display)`. Runtime signals include "Initialized overlay support", parameter failures from ioctls, DOVSTA underrun debug logs, and parent overlay operation errors.
