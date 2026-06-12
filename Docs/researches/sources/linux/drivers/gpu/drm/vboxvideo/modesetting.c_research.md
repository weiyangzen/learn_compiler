# Research: sources/linux/drivers/gpu/drm/vboxvideo/modesetting.c

## Purpose
Provides HGSMI command helpers for display mode information, pointer input mapping, and host-provided mode hints.

## Important APIs/Data Structures
- `hgsmi_process_display_info()` sends per-screen mode geometry and framebuffer layout.
- `hgsmi_update_input_mapping()` reports the virtual desktop rectangle for absolute pointer mapping.
- `hgsmi_get_mode_hints()` queries host mode hints into an array of `vbva_modehint` records.

## Control Flow
- Helpers allocate VBVA command buffers, populate protocol structs, submit to host, and free buffers; mode-hint querying copies the returned trailing array after checking host return code.

## Dependencies
- Depends on HGSMI buffer helpers, VBVA command ids and structs, and VirtualBox status values.

## Integration Points
- Called by `vbox_mode.c` during modesets and by `vbox_irq.c` when refreshing hotplug/mode hints.

## Risks
- Mode hint array size is `screens * sizeof(struct vbva_modehint)` and must match allocated users of `last_mode_hints`.
- A failed mode-hint query returns `-EIO` and can suppress hotplug updates.

## Test/Build Signals
- Runtime signals include host window resizing, correct pointer coordinate mapping, and mode hints reflected in connector state.
