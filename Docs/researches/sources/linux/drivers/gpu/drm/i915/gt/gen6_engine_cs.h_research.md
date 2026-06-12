# Research: sources/linux/drivers/gpu/drm/i915/gt/gen6_engine_cs.h

## Purpose
This header declares Gen6, Gen7, and Haswell command streamer callbacks.

## Important APIs/Data Structures
It declares render/video/copy flush helpers, breadcrumb emitters for render and non-render engines, batch-buffer start helpers, and IRQ enable/disable helpers including Haswell vector variants.

## Control Flow
The header has declarations only. Runtime command emission is implemented in `gen6_engine_cs.c`.

## Dependencies
It includes Linux integer types and `intel_gpu_commands.h`, and forward-declares request and engine structures.

## Integration Points
Engine initialization code uses these prototypes to bind generation-specific callbacks for cache management, breadcrumb signaling, batch execution, and IRQ control.

## Risks
Callers must pair these callbacks with compatible hardware generations and correct ring reservation sizes. Header/API drift from the C file or engine setup code would cause compile failures.

## Test/Build Signals
Build signals are successful compilation of engine setup users. Runtime signals are exercised through request submission, flush/invalidate behavior, breadcrumbs, and IRQ handling on Gen6/Gen7/Haswell hardware.
