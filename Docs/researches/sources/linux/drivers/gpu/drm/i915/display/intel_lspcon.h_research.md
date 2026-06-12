# Research: sources/linux/drivers/gpu/drm/i915/display/intel_lspcon.h

## Purpose
Declares the LSPCON bridge lifecycle and infoframe hook API.

## Important APIs and Data Structures
Forward-declares connector state, CRTC state, digital port, and encoder structures. Exports initialization, active-state query, HDR capability detection, resume, PCON wait, infoframe status, and digital-port infoframe hook functions.

## Control Flow
Digital port setup calls `intel_lspcon_init()`, mode/resume code calls resume and wait helpers, and HDMI infoframe code routes write/read/set/enabled operations through the hook functions.

## Dependencies
Header-level dependency is Linux types; implementation uses DP AUX, DRM HDMI, and display register helpers.

## Integration Points
Used by digital port setup and HDMI-over-DP bridge paths.

## Risks
Callers must check `intel_lspcon_active()` before relying on LSPCON behavior; some hooks assume a valid active LSPCON and log errors otherwise.

## Test and Build Signals
Compile digital port and HDMI infoframe users, and run bridge initialization/resume tests with LSPCON VBT entries.
