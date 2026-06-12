# Research: sources/linux/drivers/gpu/drm/vboxvideo/vbox_mode.c

## Purpose
Implements VirtualBox KMS mode configuration: CRTCs, planes, cursor handling, connectors, EDID generation, modeset programming, dirty-rectangle VBVA updates, and mode config initialization.

## Important APIs/Data Structures
- `vbox_mode_init()` and `vbox_mode_fini()` manage DRM mode config lifetime.
- Plane helper callbacks validate/update/disable primary and cursor planes.
- Connector callbacks implement detect, fill modes, get modes, and destroy.
- Internal helpers include `vbox_do_modeset()`, `vbox_set_view()`, `vbox_set_up_input_mapping()`, and object creation helpers.

## Control Flow
- Atomic primary updates compute framebuffer offsets, update cached CRTC geometry, adjust input mapping, send view/mode info to host, and submit dirty rectangles through VBVA records.
- Cursor updates validate maximum 64x64 ARGB cursors, copy pixels plus a generated AND mask into `cursor_data`, and upload the pointer shape through HGSMI.
- Mode init creates one primary plane, optional cursor plane, CRTC, encoder, and VGA connector per VirtualBox screen, then resets mode config.
- Mode probing reports host flags/caps, adds no-EDID modes, creates a preferred CVT mode from host hints, publishes synthetic EDID, and sets suggested offset properties.

## Dependencies
- Depends on DRM atomic helpers, GEM VRAM and shadow plane helpers, EDID/mode helpers, VBVA/HGSMI protocol helpers, VBE max resolution constants, and `vbox_private` state.

## Integration Points
- Consumes mode hints from `vbox_irq.c`, hardware capabilities from `vbox_main.c`, HGSMI helpers from `modesetting.c`/`hgsmi_base.c`, and VBVA ring helpers from `vbva_base.c`.

## Risks
- Modeset and cursor paths share host-facing state under `hw_mutex`; missing locking can race VBVA/HGSMI commands.
- Input mapping behavior differs for single large framebuffer versus per-output buffers, making multi-monitor layout sensitive to CRTC offsets and mode hints.
- Cursor mask generation and hotspot clamping must match host expectations.

## Test/Build Signals
- Runtime signals include successful connector probing, host window mode changes, dirty rectangle updates, cursor visibility, and DRM atomic commits.
