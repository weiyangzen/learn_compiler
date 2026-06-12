# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_engine.h

## Purpose
This header is the central API and inline helper contract for i915 command streamers. It defines engine register access helpers, engine masks, status-page offsets, execlist helpers, initialization/cleanup declarations, idle/reset/diagnostic APIs, virtual/parallel engine creation, and engine property clamps.

## Important APIs/Data Structures
- Register helpers: `ENGINE_READ*`, `ENGINE_WRITE*`, `ENGINE_READ64`, and indexed variants.
- Engine mask helpers: `HAS_ENGINE()`, `RCS_MASK()`, `BCS_MASK()`, `VDBOX_MASK()`, `VEBOX_MASK()`, and `CCS_MASK()`.
- Status page offsets such as `I915_GEM_HWS_PREEMPT`, `I915_GEM_HWS_SEQNO`, `I915_GEM_HWS_GGTT_BIND`, `I915_GEM_HWS_PXP`, and `I915_GEM_HWS_GSC`.
- Declarations for engine init, cleanup, resume, stop, idle checks, dumps, IRQ control, pinned kernel contexts, virtual/parallel creation, hung-entity capture, and CCS enablement.

## Control Flow
Inline helpers wrap uncore MMIO access using an engine's `mmio_base`. Status-page read/write helpers use `READ_ONCE()`, `WRITE_ONCE()`, and cache flushes for coherent HWSP communication. Virtual/parallel helpers delegate to backend `cops` callbacks. Heartbeat and GuC helpers report feature availability through engine properties and submission method.

## Dependencies
- DRM cache/util, Linux hashtable/irq_work/random/seqlock, PMU/request/selftest, engine/GT/timeline/workaround types.
- Register macros used by callers must accept an engine MMIO base parameter.

## Integration Points
- Included by most GT engine, context, scheduler, PM, and debug files.
- Provides the hardware status page layout used by breadcrumb and timeline seqno writes.
- The declared APIs are implemented mainly in `intel_engine_cs.c`, PM, heartbeat, and submission backend files.

## Risks
- MMIO helper macros rely on correct register macro shape and `engine->mmio_base`.
- Status-page offsets are shared ABI-like internal constants for GPU command emission.
- Feature helpers such as GuC/heartbeat behavior affect reset and hangcheck policy.

## Test/Build Signals
- Compile-time macro expansion catches incompatible register definitions.
- Debug assertions in inline helpers and implementation files validate virtual-engine and preemption assumptions.
- Engine dumps expose many values declared here.
