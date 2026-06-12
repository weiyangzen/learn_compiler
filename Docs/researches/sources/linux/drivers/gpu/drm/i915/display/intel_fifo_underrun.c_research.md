# Research: sources/linux/drivers/gpu/drm/i915/display/intel_fifo_underrun.c

## Purpose
Handles display FIFO underrun reporting for CPU pipes and PCH transcoders. It enables/disables underrun interrupts around modesets, logs first underruns, clears diagnostic registers, checks platforms with shared or missing IRQs, and notifies FBC to shut down after underruns.

## Important APIs/Data Structures
- Public APIs: `intel_init_fifo_underrun_reporting()`, `intel_set_cpu_fifo_underrun_reporting()`, `intel_set_pch_fifo_underrun_reporting()`, IRQ handlers, and immediate check functions.
- Uses per-CRTC flags `cpu_fifo_underrun_disabled` and `pch_fifo_underrun_disabled`.
- Diagnostic helpers read `UNDERRUN_DBG1`, `UNDERRUN_DBG2`, FBC debug status, and package C-state status.

## Control Flow
Modeset code toggles reporting with spinlock protection. Enabling clears stale debug info first; disabling masks platform-specific interrupt sources and may report uncleared status. IRQ handlers disable further reporting on the affected pipe/transcoder to prevent storms, trace and log the underrun, read debug info, and call FBC underrun handling for CPU underruns. Immediate check functions poll status registers on platforms where shared/missing IRQs can hide events.

## Dependencies
Uses display IRQ helpers, MMIO accessors, platform/PCH checks, underrun register definitions from general display regs, FBC debug/disable hooks, tracing, DRM logging, and spinlocks.

## Integration Points
Called from modeset enable/disable code, display IRQ handlers, platform init, and FBC. PCH paths integrate with south-display interrupt helpers; CPU paths differ across GMCH, ILK/SNB, IVB, and BDW+.

## Risks
Shared interrupt bits mean disabling one pipe can mask all underrun reporting on some generations. Stale diagnostic latches can be misattributed, so the code clears them before enabling. IRQ handlers must be safe during early init when CRTC lookup can fail. Any missed disable can flood logs or CPU.

## Test/Build Signals
Build requires display IRQ/register helpers. Runtime signals are single underrun log per event until modeset reset, debug details when supported, no IRQ storms, FBC disabling after CPU underrun, and correct behavior on GMCH/PCH/shared-error platforms.
