# Research: sources/linux/include/video/display_timing.h

## Purpose
This internal video header defines generic display timing data structures used to describe panel/display modes before conversion to concrete videomode or DRM timing formats.

## Important APIs/Data Structures
`enum display_flags` records sync polarities, data enable, pixel data edge, interlacing, and double-scan flags. `timing_entry` stores min/typ/max values. `display_timing` groups pixel clock, active area, blanking/front/back porch, sync lengths, and flags. `display_timings` stores multiple timing entries and native-mode index. `display_timings_get()` returns one timing by index, and `display_timings_release()` releases a timing set.

## Control Flow
Panel or firmware parsers allocate/populate `display_timings`; drivers select native or indexed timings and translate them into hardware mode registers.

## Dependencies
It includes Linux bitops and types.

## Integration Points
It integrates with panel drivers, device-tree display timing parsers, framebuffer mode setup, and DRM bridge/panel conversion code.

## Risks
Min/typ/max timing interpretation must be consistent. Invalid native indexes or missing timings can cause null returns or bad mode programming.

## Test/Build Signals
Signals include display parser builds, successful timing selection, and resulting video modes matching panel datasheets.
