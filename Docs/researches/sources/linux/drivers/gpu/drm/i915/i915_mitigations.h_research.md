# Research: sources/linux/drivers/gpu/drm/i915/i915_mitigations.h

## Purpose
This header exposes the i915 mitigation decision needed by code that clears residual GPU state.

## Important APIs and Data Structures
It declares `bool i915_mitigate_clear_residuals(void)`.

## Control Flow
There is no header control flow. The implementation reads the module-parameter bitmask in `i915_mitigations.c`.

## Dependencies
The header includes `<linux/types.h>` for `bool`.

## Integration Points
GT context-management or workaround code can include this header to gate residual-clearing behavior without depending on module parameter internals.

## Risks
The single exported query hides whether the decision came from `auto`, explicit enable, or explicit disable. Callers should treat it as a policy boolean only.

## Test/Build Signals
Build succeeds when callers can link against `i915_mitigations.c`. Runtime behavior should be validated through the module parameter parser.
