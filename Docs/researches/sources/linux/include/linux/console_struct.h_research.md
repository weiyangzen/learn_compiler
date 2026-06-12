# Research: sources/linux/include/linux/console_struct.h

## Purpose
Defines the internal virtual console state structure used by the VT layer and console drivers.

## Important APIs/Data Structures
`struct vc_data` stores per-virtual-console geometry, screen buffer pointers, cursor state, attributes, scrollback, mode flags, palette, font, selection, UTF-8/translation state, escape-sequence parser state, tab stops, timers, and work items. `struct vc` wraps a `vc_data` pointer and SAK work item, and `vc_cons` is the global console array. Helpers include `vc_font_pitch()`, `vc_font_size()`, `vc_SAK()`, `con_is_visible()`, and cursor-shape macros such as `CUR_MAKE()`, `CUR_SIZE()`, and `CUR_SET()`.

## Control Flow
The VT layer updates `vc_data` as characters arrive, escape sequences are parsed, modes change, or the active console switches. Console drivers consume fields such as screen buffers, dimensions, cursor state, and fonts when drawing or saving/restoring the display.

## Dependencies
The header depends on `linux/vt.h`, wait queues, workqueues, font structures, unicode page dictionaries, and `MAX_NR_CONSOLES`.

## Integration Points
It is the shared state contract between keyboard/TTY input, VT emulation, console switch drivers from `console.h`, selection, font management, and sysfs/vcs helpers.

## Risks
This structure is broad and stateful; field layout or semantic changes can break drivers that directly inspect it. Escape-sequence parser fields and screen-buffer pointers are sensitive to locking and active-console transitions. Cursor macros encode bit fields and must stay compatible with existing users.

## Test/Build Signals
Build with VT console drivers and font support. Runtime validation includes console switching, resizing, cursor shape changes, UTF-8 and translation handling, scrollback, blank/unblank, SAK work, and visible-console checks.
