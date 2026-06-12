# Research: sources/linux/drivers/gpu/drm/i915/display/intel_crtc_state_dump.h

## Purpose
This header exposes the CRTC state dump interface and the output-format name helper used by i915 display diagnostics. It keeps users of the debug dump decoupled from the implementation details in `intel_crtc_state_dump.c`.

## Important APIs and Data Structures
- `intel_crtc_state_dump(const struct intel_crtc_state *crtc_state, struct intel_atomic_state *state, const char *context)` is the public diagnostic dump entry point.
- `intel_output_format_name(enum intel_output_format format)` returns a human-readable name for an output format enum.
- The header forward-declares `struct intel_crtc_state`, `struct intel_atomic_state`, and `enum intel_output_format` rather than pulling in full display state definitions.

## Control Flow
- This file has no runtime control flow. It provides include guards, forward declarations, and function prototypes.
- Callers include this header and pass an already-built CRTC state plus an optional atomic state to the implementation.

## Dependencies
- Uses only C forward declarations and does not include other headers.
- The implementation depends on i915 display state definitions, but callers do not inherit those dependencies through this header.

## Integration Points
- Modeset, state verification, and debug paths can include this header to invoke the CRTC dump.
- Shared diagnostic stringification of `enum intel_output_format` is available to other display modules through the same header.

## Risks
- The closing include-guard comment names `__INTEL_CRTC_STATE_H__` instead of `__INTEL_CRTC_STATE_DUMP_H__`; this is cosmetic but can confuse readers.
- Any signature drift between this header and `intel_crtc_state_dump.c` would break builds.
- Forward declarations keep compile dependencies low, but callers must include full definitions when they dereference the related types.

## Test and Build Signals
- Build signal is that all callers compile against these prototypes without needing extra includes from this header.
- Link signal is that both declared functions are defined exactly once by `intel_crtc_state_dump.c`.
- Runtime validation belongs to the `.c` file: enabling KMS debug and invoking `intel_crtc_state_dump()` should produce formatted state output.
