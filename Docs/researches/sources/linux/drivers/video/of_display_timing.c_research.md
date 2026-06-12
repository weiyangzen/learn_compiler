# Research: sources/linux/drivers/video/of_display_timing.c

## Purpose
This file parses devicetree `display-timings` nodes into `struct display_timings` and `struct display_timing` objects. It handles timing properties that may be single typical values or min/typ/max triples and records sync/pixel-clock flags.

## Important APIs/Data Structures
Exported APIs are `of_get_display_timing()` and `of_get_display_timings()`. Internal helpers include `parse_timing_property()` and `of_parse_display_timing()`. Data structures include `struct timing_entry`, `struct display_timing`, and `struct display_timings`.

## Control Flow
`parse_timing_property()` finds a property, accepts either one cell or three cells, and fills min/typ/max. `of_parse_display_timing()` zeros the output timing, parses all required porch/active/sync/clock properties, reads optional polarity and scan flags, and fails if any required property failed. `of_get_display_timing()` reads one named child timing node. `of_get_display_timings()` finds the `display-timings` child, selects `native-mode` or the first child, allocates a timing pointer array sized from child count, parses each child, records the native index, and returns the populated list; failure paths release nodes and allocated timing data.

## Dependencies
The parser depends on OF property APIs, memory allocation, display timing structures, scoped child iteration, and `display_timings_release()` from the video timing helpers.

## Integration Points
Display drivers use this to consume panel/controller timings from devicetree. `of_videomode.c` builds on it to return a single `struct videomode`, and `wm8505fb.c` calls the exported helpers during probe.

## Risks
The function fails the entire timing set on one malformed child, intentionally rejecting bad devicetrees. The returned list is heap-allocated and must be released by callers. Native-mode handling holds a node reference that must stay balanced across all error paths.

## Test/Build Signals
Build signals are GPL exports. Tests should cover one-cell and three-cell properties, missing required fields, optional polarity flags, native phandle selection, fallback to first child, empty timing lists, and allocation-failure paths.
