# Research: sources/linux/drivers/gpu/drm/i915/gt/gen2_engine_cs.h

## Purpose
This header declares Gen2-Gen5 engine command streamer helper callbacks.

## Important APIs/Data Structures
It declares flush helpers for Gen2 and Gen4 render/video engines, breadcrumb emitters for Gen2 and Gen5, batch-buffer start helpers for i830/Gen2/Gen4, and IRQ enable/disable functions for Gen2 and Gen5.

## Control Flow
The header contains declarations only; runtime behavior is implemented in `gen2_engine_cs.c`.

## Dependencies
It includes Linux integer types and forward-declares `struct i915_request` and `struct intel_engine_cs`.

## Integration Points
The declarations are consumed by engine setup code that assigns generation-specific callbacks for request emission and IRQ handling.

## Risks
Prototype mismatches would break engine callback assignment. Callers must pass requests and engines from compatible hardware generations.

## Test/Build Signals
Build signals are successful compilation of users against these prototypes. Runtime signals are covered by request submission, breadcrumb completion, and IRQ behavior on supported legacy platforms.
