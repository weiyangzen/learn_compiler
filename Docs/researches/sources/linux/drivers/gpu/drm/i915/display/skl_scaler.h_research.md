# Research: sources/linux/drivers/gpu/drm/i915/display/skl_scaler.h

## Purpose

`skl_scaler.h` declares the SKL+ scaler API for atomic validation, commit programming, readout, CASF setup, workarounds, mode validation, and prefill/CDCLK constraint calculations.

## Important APIs/Data Structures

- Atomic API: `skl_update_scaler_crtc()`, `skl_update_scaler_plane()`, and `intel_atomic_setup_scalers()`.
- Commit/readout API: `skl_pfit_enable()`, `skl_program_plane_scaler()`, `skl_detach_scalers()`, `skl_scaler_disable()`, and `skl_scaler_get_config()`.
- CASF and mode helpers: `skl_scaler_setup_casf()` and `skl_scaler_mode_valid()`.
- Workaround helpers: `adl_scaler_ecc_mask()` and `adl_scaler_ecc_unmask()`.
- Constraint helpers: `skl_scaler_max_total_scale()`, `skl_scaler_max_scale()`, `skl_scaler_max_hscale()`, and first/second scaler prefill line/adjustment helpers for current and worst-case state.

## Control Flow

The header has no implementation flow, but it exposes the intended sequence. Atomic check stages CRTC/plane scaler needs, resolves scaler IDs, commit code programs or detaches scalers, readout reconstructs scaler state, and latency/CDCLK code queries scale/prefill limits.

## Dependencies

It forward-declares DRM mode status/display mode, i915 atomic/display/CRTC/plane state, DSB, and output format types. Implementations depend on scaler state embedded in CRTC and plane state plus SKL scaler register definitions from broader display register headers.

## Integration Points

Atomic modeset code, plane programming, CRTC panel fitting, CASF, display workaround code, readout, VRR guardband, and CDCLK/prefill code all include this header. It is the contract between user-visible scaling requests and hardware scaler assignment/programming.

## Risks

Callers must respect the staged-allocation sequence: programming a plane scaler before `intel_atomic_setup_scalers()` assigns a valid `scaler_id` can index invalid state. Prefill helpers expose worst/current variants, and using the optimistic version for safety checks can underestimate latency. Workaround helpers are platform-specific despite generic declarations.

## Test/Build Signals

Build should verify prototypes match `skl_scaler.c`. Runtime signals include valid scaler IDs after atomic check, correct pipe/plane binding during commit, clean detach on disable, CASF and panel-fit behavior, and stable prefill/CDCLK decisions when scaling changes.
