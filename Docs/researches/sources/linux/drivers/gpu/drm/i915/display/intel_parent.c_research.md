# Research: sources/linux/drivers/gpu/drm/i915/display/intel_parent.c

## Purpose
This file provides typed convenience wrappers around the generic `display->parent` function-pointer interface. It lets display code call parent driver services without directly dereferencing nested callback tables throughout the codebase.

## Important APIs/Data Structures
Wrapper groups cover DPT, frontbuffer, HDCP GSC, IRQ, overlay, panic, PC8, pcode, RPS, stolen memory, VMA, and generic feature queries. The central data structure is `struct intel_display`, specifically its `parent` callback table from `drm/intel/display_parent_interface.h`.

## Control Flow
Most functions are straight-through calls into `display->parent` subinterfaces. Optional interfaces are guarded with null checks or `drm_WARN_ON_ONCE()` depending on whether the service is expected. Some wrappers adapt arguments, such as passing `display->drm`, converting default pcode timeout, or returning default values when optional callbacks are absent.

## Dependencies
The file depends on DRM print helpers, the display parent interface, Intel display core, and opaque types such as GEM objects, DPT, frontbuffer, HDCP GSC context, VMA, stolen nodes, fences, and panic buffers.

## Integration Points
It decouples display code from parent-driver implementation details. Overlay, stolen memory, pcode, frontbuffer, RPS, and IRQ users in this subset call these wrappers rather than raw parent callbacks.

## Risks
Some callback tables are assumed present and dereferenced directly; missing parent implementations will crash rather than fail gracefully. Optional wrappers return neutral values, so callers must distinguish "feature absent" from successful false/zero where relevant.

## Test/Build Signals
Build signals include prototype alignment with `display_parent_interface.h`. Runtime signals are WARN_ON_ONCE messages for missing expected parent services and any error codes propagated from parent callbacks.
