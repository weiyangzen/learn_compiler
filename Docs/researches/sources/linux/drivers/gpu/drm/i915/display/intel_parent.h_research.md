# Research: sources/linux/drivers/gpu/drm/i915/display/intel_parent.h

## Purpose
This header declares the display-to-parent wrapper API used by Intel display code to access services implemented outside the display-only layer.

## Important APIs/Data Structures
It forward declares `dma_fence`, DRM file/GEM/scanout objects, `i915_vma`, `intel_display`, DPT/frontbuffer/HDCP/panic/stolen structures, and declares wrappers for DPT, frontbuffer, HDCP GSC, IRQ, overlay, panic, PC8, pcode, RPS, stolen memory, VMA fence IDs, AUX CCS/fenced-region/vGPU feature queries, and fence priority.

## Control Flow
The header contains no runtime logic. It defines grouped function prototypes matching the wrapper groups in `intel_parent.c`.

## Dependencies
The only include is Linux types. Concrete service interfaces are hidden behind forward declarations and the implementation's parent callback table.

## Integration Points
This is the main include for display modules needing parent services, including overlay, pipe CRC IRQ synchronization, memory/object operations, pcode requests, and stolen memory management.

## Risks
Because wrappers are broad and typed, signature drift between this header, implementation, and parent callback definitions can break many display modules. Optional service semantics are not visible in prototypes and must be known by callers.

## Test/Build Signals
Build coverage must include all wrapper groups and parent interface implementations. Runtime validation is through callers and `intel_parent.c` warnings/errors.
