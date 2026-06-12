# Research: sources/linux/drivers/gpu/drm/vc4/vc4_regs.h

## Purpose
Provides central register offsets, bit masks, and field helpers for VC4 display and 3D hardware blocks. It covers V3D, pixel valves, HVS/scaler generations, HDMI/CEC/audio/video fields, and display-list word encodings.

## Important APIs/Data Structures
- `VC4_MASK`, `VC4_SET_FIELD`, `VC4_GET_FIELD`: generic field helpers with `FIELD_FIT` warnings.
- `VC6_SET_FIELD`, `VC6_GET_FIELD`: generation-selecting helpers for VC6C versus VC6D scaler fields.
- `V3D_*`: identification, cache, interrupt, command-thread, binner, VPM, perf-counter, and debug registers.
- `PV_*`: pixel-valve timing/control/status/interrupt fields.
- `SCALER_*`, `SCALER5_*`, `SCALER6_*`, `SCALER6D_*`: HVS global/channel registers and display-list field encodings for multiple generations.
- `enum hvs_pixel_format` and `HVS_PIXEL_ORDER_*`: HVS pixel format/order constants used by plane setup.
- HDMI/CEC/MAI/video-field macros used by HDMI-side files in the same driver family.

## Control Flow
No runtime flow exists in this header. It supplies compile-time constants and statement-expression helpers that encode values into hardware fields and warn when the value does not fit.

## Dependencies
- Linux `<linux/bitfield.h>` and `<linux/bitops.h>` for `FIELD_PREP`, `FIELD_GET`, `FIELD_FIT`, `GENMASK`, and `BIT`.
- `VC6_SET_FIELD`/`VC6_GET_FIELD` assume a local `hvs` variable with `hvs->vc4->gen`, so callers must use them only in matching contexts.

## Integration Points
- V3D register definitions are used by `vc4_v3d.c`, `vc4_perfmon.c`, interrupt handling, and command submission.
- HVS/scaler definitions are used heavily by `vc4_plane.c`, CRTC/HVS setup, and TXP writeback.
- Packet and render helpers include this header indirectly for field packing.
- Debugfs register tables use the offsets to expose hardware state.

## Risks
- Register fields are a global hardware contract; incorrect masks affect many source files at once.
- Generation-specific aliases and duplicate-looking definitions require careful maintenance when adding new SoCs.
- Statement-expression macros can evaluate context-specific names and produce warnings rather than hard errors, so tests must exercise encoded field ranges.
- The listed snapshot contains duplicate macro lines in several areas, which are benign when identical but can hide accidental divergence.

## Test/Build Signals
- Full VC4 DRM build is the main compile signal because most driver files include this header.
- Runtime debugfs dumps, modeset validation, V3D identification checks, HDMI/CEC behavior, and perf-counter operation provide hardware-facing signals.
