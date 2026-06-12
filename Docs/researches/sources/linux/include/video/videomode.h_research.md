# Research: sources/linux/include/video/videomode.h

## Purpose
This header defines a subsystem-independent video mode description and conversion helpers from display timing data.

## Important APIs/Data Structures
`struct videomode` stores pixel clock in Hz, active horizontal/vertical dimensions, front/back porch widths, sync lengths, and `enum display_flags`. The exported functions are `videomode_from_timing`, which converts a single `struct display_timing`, and `videomode_from_timings`, which selects and converts one entry from `struct display_timings` by index.

## Control Flow
Display drivers or panel code parse timing data, call one of the conversion helpers, and then use the resulting normalized `videomode` fields to program display controllers or bridge hardware. `videomode_from_timings` adds index-based selection and error reporting for a timing table.

## Dependencies
The header includes Linux types and `<video/display_timing.h>` for timing structures and display flags. Implementations of the declared functions live elsewhere.

## Integration Points
It integrates device-tree/display-timing parsing with fbdev/DRM/panel mode programming by providing a neutral mode shape that is not tied to one subsystem.

## Risks
The structure stores raw timing values; callers must understand whether their hardware expects totals, porch lengths, or sync endpoints. Incorrect index selection from `display_timings` can program an unintended mode. Pixel-clock units are Hz, while some older framebuffer code uses picoseconds or kHz.

## Test/Build Signals
Build signals include successful compilation with display timing headers and linked helper implementations. Runtime/test signals include conversion tests that preserve timing fields and driver mode programming that matches panel specifications.
