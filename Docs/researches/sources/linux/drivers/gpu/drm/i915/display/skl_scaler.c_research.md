# Research: sources/linux/drivers/gpu/drm/i915/display/skl_scaler.c

## Purpose

`skl_scaler.c` manages SKL+ pipe and plane scalers. It validates scaling requests, stages scaler users in atomic CRTC state, allocates scaler IDs, programs pipe/plane scaler registers and filters, handles CASF and panel fitting, detaches unused scalers, reads pipe-scaler state back, applies ADL ECC masking workarounds, and provides scaler prefill/CDCLK constraint helpers.

## Important APIs/Data Structures

- Atomic staging/setup: `skl_update_scaler_crtc()`, `skl_update_scaler_plane()`, and `intel_atomic_setup_scalers()`.
- Programming/readout: `skl_pfit_enable()`, `skl_program_plane_scaler()`, `skl_detach_scalers()`, `skl_scaler_disable()`, `skl_scaler_get_config()`, and `skl_scaler_setup_casf()`.
- Mode/WA/constraint helpers: `skl_scaler_mode_valid()`, `adl_scaler_ecc_mask()`, `adl_scaler_ecc_unmask()`, max-scale helpers, and prefill helpers.
- State is carried in `crtc_state->scaler_state`, per-scaler `in_use/mode/hscale/vscale`, CRTC `pch_pfit`, and plane `scaler_id`.

## Control Flow

Atomic check first calls update helpers for CRTC and planes. These decide whether scaling is needed, detach no-longer-needed users, reject interlaced IF-ID scaling, check source/destination/pipe size limits, and set scaler-user bits. `intel_atomic_setup_scalers()` counts requested users, rejects requests exceeding `crtc->num_scalers`, then allocates scaler IDs for CRTC or plane users. Allocation accounts for CASF needing scaler 1 and older HQ/dynamic mode behavior.

Commit programming writes filter coefficients for nearest-neighbor when needed, computes initial phases, binds scalers either to the pipe or a plane, and programs control, phase, position, and size registers. Detach paths clear registers for unused or disabled scalers. Readout finds a pipe-bound scaler, detects CASF versus panel fitting, reconstructs destination rectangles, and updates scaler state.

## Dependencies

The file depends on DRM rectangle helpers, framebuffer format metadata, i915 display register helpers, CASF, display workarounds, tracing, plane helpers, and DSB writes. It assumes CRTC/plane atomic state already contains pipe source, panel-fit destination, plane source/destination, framebuffer format/modifier, and scaling filter.

## Integration Points

Atomic modeset validation uses scaler staging before final plane/CRTC checks. Plane and CRTC commit code call scaler programming and detach routines. CASF setup and sharpness readout integrate with scaler 1 on supported platforms. Prefill/CDCLK and VRR guardband code consume scaler prefill and maximum-scale helpers.

## Risks

Scaler availability is shared between CRTC panel fitting/CASF and planes, so allocation order and existing users matter. Platform limits differ by display version, YUV semiplanar format, HDR plane, and scaler ID. Initial phase calculations ignore subpixel source coordinates. Some prefill/max-scale helpers are conservative and marked FIXME. CASF and PCH panel fitting are mutually exclusive. ADL ECC masking must be paired with unmasking to avoid hiding fatal display errors.

## Test/Build Signals

Build signals include successful references to scaler registers, CASF, DSB, tracing, and plane helpers. Runtime tests should cover plane scaling, panel fitting, CASF, nearest-neighbor filters, YUV semiplanar planes, HDR planes, insufficient-scaler rejection, interlaced rejection, scaler detach on plane disable, readout after BIOS/firmware setup, and underrun-free operation with scaler prefill constraints.
