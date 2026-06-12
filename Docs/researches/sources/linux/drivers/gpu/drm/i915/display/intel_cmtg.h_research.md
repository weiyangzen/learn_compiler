# Research: sources/linux/drivers/gpu/drm/i915/display/intel_cmtg.h

## Purpose
`intel_cmtg.h` exposes the CMTG sanitization hook to the wider display initialization code. It keeps CMTG internals private and declares only the entry point needed to clean inherited hardware state.

## Important APIs and Data Structures
- The header forward-declares `struct intel_display`.
- `intel_cmtg_sanitize(struct intel_display *display)` is the only exported function.

## Control Flow
Display initialization or sanitization code calls `intel_cmtg_sanitize()` when it needs inherited CMTG state read and, where safe, disabled. All actual readout and programming decisions live in `intel_cmtg.c`.

## Dependencies
The header has no includes and depends only on the caller having or accepting the forward declaration of `struct intel_display`.

## Integration Points
This is the integration contract between display startup/sanitize code and CMTG-specific cleanup. It allows the call site to remain unaware of CMTG A/B, transcoder secondary mode, clock-select registers, and platform constraints.

## Risks
The intentionally narrow API means callers cannot inspect whether CMTG was disabled or left active because a modeset would be required. Correct call ordering remains external to the header: the implementation expects to run before relevant port PLLs are disabled.

## Test and Build Signals
Build failures would show signature drift between caller and implementation. Runtime validation is by observing the implementation's debug output and whether firmware-enabled CMTG is safely disabled during display sanitization.
