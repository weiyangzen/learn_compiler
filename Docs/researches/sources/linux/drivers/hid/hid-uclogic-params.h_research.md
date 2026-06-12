# Research: sources/linux/drivers/hid/hid-uclogic-params.h

## Purpose
Defines the UC-Logic parameter contract shared between the parameter discovery layer and the core HID driver.

## Important APIs/Data Structures
- `UCLOGIC_MOUSE_FRAME_QUIRK` and `UCLOGIC_BATTERY_QUIRK`: device table quirk flags.
- `enum uclogic_params_pen_inrange`: normal, inverted, or absent pen in-range reporting modes.
- `enum uclogic_params_frame_type`: buttons, dial, or mouse-like frame layout.
- `struct uclogic_params_pen`: pen descriptor fragment, report ID, subreports, and raw-event rewrite flags.
- `struct uclogic_params_frame`: frame descriptor fragment, report ID, suffix, device ID/touch/dial/rotary rewrite metadata.
- `struct uclogic_raw_event_hook`: raw event payload plus work item.
- `struct uclogic_params` and `struct uclogic_drvdata`: complete interface parameters and driver runtime state.

## Control Flow
This header has no executable control flow. Its comments define how zero-filled structures behave as no-op configurations, how invalid interfaces are represented, and how descriptor fragments are later assembled without relying on order.

## Dependencies
- Linux USB/HID headers for device types and input-facing declarations.
- Linux list API for raw event hook lists.

## Integration Points
- Consumed by `hid-uclogic-core.c` for probe, descriptor fixup, input mapping, input naming, raw-event rewriting, and driver data.
- Implemented by `hid-uclogic-params.c`, which fills and cleans these structures.
- Indirectly tied to descriptor placeholder IDs and report IDs from `hid-uclogic-rdesc.h`.

## Risks
- The header intentionally encodes report byte offsets; mismatches with descriptors or raw reports cause incorrect event mutation.
- Several fields are meaningful only when a report ID or touch byte is nonzero, so callers must respect the documented validity conditions.
- `desc_ptr` ownership is kmalloc-based and must follow the cleanup API to avoid leaks or double frees.

## Test/Build Signals
- Build failures in core/params code catch structure and prototype mismatches.
- KUnit tests in the adjacent UC-Logic files exercise selected contracts such as event hooks and descriptor parameter parsing.
