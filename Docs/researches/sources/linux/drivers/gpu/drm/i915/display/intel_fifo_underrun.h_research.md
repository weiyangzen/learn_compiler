# Research: sources/linux/drivers/gpu/drm/i915/display/intel_fifo_underrun.h

## Purpose
Declares FIFO underrun reporting controls and IRQ/check entry points used by i915 display modeset and interrupt code.

## Important APIs/Data Structures
- Exposes initialization, CPU/PCH reporting toggles, CPU/PCH IRQ handlers, and immediate CPU/PCH check functions.
- Forward declares `enum pipe`, `struct intel_crtc`, and `struct intel_display`.

## Control Flow
No executable logic. The interface supports a lifecycle where reporting is initialized per CRTC, temporarily disabled during modesets, handled in IRQ context, and polled when hardware interrupt routing is insufficient.

## Dependencies
Only Linux types and forward declarations. Implementation depends on display IRQ and register helpers.

## Integration Points
Included by display IRQ code and modeset code that controls underrun reporting around pipe/transcoder programming.

## Risks
Callers must distinguish CPU pipe underruns from PCH transcoder underruns and restore reporting after modeset-sensitive windows. Incorrect use can hide real underruns or create noisy false positives.

## Test/Build Signals
Compile coverage across display configurations. Runtime signals are underrun logs, toggling state across modesets, and polling functions catching latched underruns.
