# Research: sources/linux/drivers/gpu/drm/arm/display/komeda/komeda_event.c

## Purpose
This file formats and rate-limits Komeda hardware events for logging and optional DRM state dumps.

## Important APIs/data structures
The exported API is `komeda_print_events()`. Internal `struct komeda_str` tracks a bounded output buffer. Helpers build event strings for global and per-pipeline event masks.

## Control flow
`komeda_print_events()` combines global and pipe event masks, re-enables printing on global events or new frame boundaries, applies `err_verbosity` category bits, formats matching events into a short message, logs it, optionally dumps DRM state, and suppresses repeated logs until the next frame unless rate limiting is disabled.

## Dependencies
It depends on DRM atomic/print APIs and event bit definitions from `komeda_dev.h`.

## Integration points
The KMS IRQ handler calls this after chip IRQ decoding and before CRTC event handling. Debug behavior is controlled through `komeda_dev->err_verbosity`, exposed by debugfs.

## Risks
The static rate-limit flag is shared across devices. Formatting has a fixed 256-byte buffer and silently truncates on overflow. Duplicate names such as `FRAMETO`/`TEMR` can be appended from multiple event categories if bits overlap in semantic groups.

## Test/build signals
Runtime signals are readable `DRM_ERROR` event lines when error verbosity is enabled, optional DRM state dumps on error/warning events, and reduced duplicate logging during one frame.
