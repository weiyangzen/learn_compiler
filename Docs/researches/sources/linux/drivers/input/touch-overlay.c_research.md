# Research: sources/linux/drivers/input/touch-overlay.c

## Purpose

This file provides helper functions for touch devices that define overlay objects, such as a cropped touchscreen area or touch-sensitive button regions, in firmware properties. It maps overlay segments, filters contacts, shifts touchscreen coordinates, and reports overlay button key events.

## Important APIs/Data Structures

`struct touch_overlay_segment` stores a list node, segment origin and size, optional key code, pressed state, and tracked multitouch slot. Exported APIs are `touch_overlay_map()`, `touch_overlay_get_touchscreen_abs()`, `touch_overlay_mapped_touchscreen()`, `touch_overlay_sync_frame()`, and `touch_overlay_process_contact()`.

## Control Flow

`touch_overlay_map()` looks for a `touch-overlay` child fwnode under the input device's parent, reads each child segment's `x-origin`, `y-origin`, `x-size`, `y-size`, and optional `linux,code`, sets key capabilities for button segments, and appends devm-allocated segments to the caller's list.

At event time, `touch_overlay_process_contact()` first checks button segments so buttons win over overlapping touchscreen areas. Button contacts report key press, remember the slot, and mark the multitouch slot frame as consumed. Sliding out releases the button and allows possible normal touch processing. If no button consumes the contact, touchscreen overlay logic either shifts coordinates relative to the mapped touchscreen region or drops contacts outside the mapped region. `touch_overlay_sync_frame()` releases pressed overlay buttons whose tracked slot is no longer used.

## Dependencies

The file depends on firmware node property APIs, input core, multitouch slot helpers, list handling, devm allocation, and exported symbols for use by touchscreen drivers.

## Integration Points

Touchscreen drivers can call `touch_overlay_map()` during probe, use `touch_overlay_process_contact()` while reporting contacts, call `touch_overlay_sync_frame()` once per frame, and use `touch_overlay_get_touchscreen_abs()` to derive ABS ranges from an overlay touchscreen segment.

## Risks

Only the first non-key touchscreen segment is used by helper functions, so multiple touchscreen regions are not fully represented. Button state tracks one slot per segment; incorrect slot IDs or missing sync calls can leave keys pressed. Overlay buttons intentionally take priority over touchscreen regions, which is correct for overlaps but can surprise callers expecting raw touch coordinates. Firmware property errors abort mapping.

## Test/Build Signals

Build coverage comes from drivers using `linux/input/touch-overlay.h` and this helper object. Runtime validation should include firmware with no overlay, valid touchscreen-only overlay, button overlays, overlapping button/touchscreen regions, sliding out of a button, slot disappearance release, and coordinate shifting for mapped touchscreen areas.
