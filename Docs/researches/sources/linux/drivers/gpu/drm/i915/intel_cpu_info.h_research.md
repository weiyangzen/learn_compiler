# Research: sources/linux/drivers/gpu/drm/i915/intel_cpu_info.h

## Purpose
This header exposes CPU-family query helpers to i915 code while keeping x86-specific CPU-family headers out of broader driver includes.

## Important APIs/Data Structures
- Includes `linux/types.h` for `bool`.
- Declares `bool intel_match_g8_cpu(void)`.

## Control Flow
Consumers call the helper when deciding whether CPU-specific GPU workarounds apply. The implementation handles architecture-specific matching or returns false on unsupported architectures.

## Dependencies
- The header itself has only a generic Linux type dependency.
- The implementation supplies optional x86 CPU-id integration.

## Integration Points
- Used by i915 workaround or platform code needing CPU-generation information separate from GPU platform information.
- Prevents naming collisions with `intel_device_info.h` platform constants.

## Risks
- The narrow API hides which CPUs are in the match list, so reviewers must inspect the implementation for workaround coverage.
- Any future CPU match helpers need similarly careful naming to avoid platform namespace collisions.

## Test/Build Signals
- Header guards and a single declaration make compile failures straightforward if the implementation signature changes.
