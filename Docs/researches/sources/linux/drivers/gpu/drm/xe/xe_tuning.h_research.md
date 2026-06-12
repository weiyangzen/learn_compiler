# Research: sources/linux/drivers/gpu/drm/xe/xe_tuning.h

## Purpose
Declares the Xe tuning API for initializing, processing, and dumping GT/engine/LRC tuning state.

## Important APIs/Data Structures
- Forward declarations for `struct drm_printer`, `struct xe_gt`, and `struct xe_hw_engine`.
- Exposes initialization, three processing functions, and a dump helper.

## Control Flow
The header has no executable flow. Callers sequence initialization before processing and may later call the dump helper for diagnostics.

## Dependencies
Uses forward declarations only, keeping compile-time dependencies light.

## Integration Points
Included by GT and hardware-engine initialization code and by debug paths that print active tunings.

## Risks
The API assumes `xe_tuning_init()` has allocated active tracking before processing functions are called. The header does not enforce that ordering.

## Test/Build Signals
Prototype consistency with `xe_tuning.c` is the build signal. Runtime validation comes from successful tuning processing and dump output.
