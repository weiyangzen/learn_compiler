# Research: sources/linux/drivers/video/of_videomode.c

## Purpose
This file provides a convenience wrapper for retrieving one devicetree display timing as a `struct videomode`.

## Important APIs/Data Structures
The exported API is `of_get_videomode(struct device_node *np, struct videomode *vm, int index)`. It uses `struct display_timings` from `of_get_display_timings()` and `videomode_from_timings()` for conversion. `OF_USE_NATIVE_MODE` selects the native timing.

## Control Flow
The function obtains all display timings for a node. If no timings exist, it logs an error and returns `-EINVAL`. If the caller requested the native mode, it replaces the index with `disp->native_mode`. It converts the selected timing into `vm`, releases the timing list, and returns the conversion status.

## Dependencies
The file depends on OF APIs, display timing parsing, videomode conversion helpers, errno values, and exported symbol support.

## Integration Points
Drivers that need only one mode can call this instead of managing the full `display_timings` list. `wm8505fb.c` uses the fb-videomode variant in the same family of helpers to obtain a native mode from devicetree.

## Risks
It reparses and frees the full timings list for every call, so drivers needing multiple modes should use `of_get_display_timings()` directly. Invalid indexes propagate as `-EINVAL` from `videomode_from_timings()`.

## Test/Build Signals
Build signal is `EXPORT_SYMBOL_GPL(of_get_videomode)`. Tests should cover native-mode selection, explicit index selection, missing timings, out-of-range index, and release of allocated timings after success and failure.
