# Research: sources/linux/drivers/gpu/drm/i915/display/i9xx_display_sr.h

## Purpose
This header declares the save/restore entry points for legacy i9xx display state preservation.

## Important APIs and Data Structures
- `i9xx_display_sr_save(struct intel_display *display)` saves legacy display registers into `display->restore`.
- `i9xx_display_sr_restore(struct intel_display *display)` restores the saved registers.
- `struct intel_display` is forward-declared so consumers do not need full display type definitions from this header.

## Control Flow
- The header contains only declarations and include guards.
- Control flow is implemented in `i9xx_display_sr.c`.

## Dependencies
- Depends on consumers including the concrete `struct intel_display` definition before use.
- Has no external includes beyond its own guard.

## Integration Points
- Suspend/resume and display restore paths include this header to call legacy state preservation helpers.
- The implementation uses the shared `intel_display` restore storage.

## Risks
- There are no stubs, so any build including this header must link the implementation.
- Prototype changes must stay synchronized with all callers and `i9xx_display_sr.c`.

## Test and Build Signals
- Compile/link validation ensures both functions are provided.
- Runtime behavior is covered by tests or manual suspend/resume on affected old platforms.
