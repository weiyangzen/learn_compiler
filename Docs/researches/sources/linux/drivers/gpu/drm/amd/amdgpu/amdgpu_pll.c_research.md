# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_pll.c

## Purpose

`amdgpu_pll.c` computes display pixel PLL divider values and locates reusable pixel PLLs across CRTCs. It supports fractional feedback dividers, fixed reference/post divider constraints, ASIC-specific reference limits, and DisplayPort/non-DisplayPort sharing decisions.

## Important APIs/data structures

- `amdgpu_pll_compute` is the main exported divider solver. Inputs are `struct amdgpu_pll`, target frequency, and output pointers for dot clock, feedback divider, fractional feedback divider, reference divider, and post divider.
- `amdgpu_pll_get_use_mask` returns a bit mask of active PPLLs used by other CRTCs.
- `amdgpu_pll_get_shared_dp_ppll` finds an active PPLL used by another DP encoder.
- `amdgpu_pll_get_shared_nondp_ppll` finds a reusable non-DP PPLL when connector or adjusted clock/spread-spectrum state matches.
- Internal helpers `amdgpu_pll_reduce_ratio` and `amdgpu_pll_get_fb_ref_div` normalize ratios and derive feedback/reference divider pairs.

## Control flow

PLL computation first derives the target clock scale, divider min/max values, and allowed post divider range from `struct amdgpu_pll` flags. It reduces the target/reference frequency ratio, iterates possible post dividers, computes candidate feedback/reference dividers, and keeps the candidate with the smallest clock error. It then recomputes final dividers, reduces them again, applies a small-fractional-divider jitter avoidance rule, and writes the final output values.

PPLL sharing helpers walk `dev->mode_config.crtc_list`, skip the current CRTC, convert to `struct amdgpu_crtc`, and inspect `pll_id`, encoder mode, connector identity, adjusted clock, mode clock, and spread-spectrum state.

## Dependencies

- DRM mode configuration and CRTC lists.
- AMDGPU display structures such as `struct amdgpu_crtc` and `struct amdgpu_pll`.
- AtomBIOS encoder mode helpers and constants such as `ATOM_PPLL_INVALID` and `ENCODER_MODE_IS_DP`.
- Kernel math helpers: `gcd`, `DIV_ROUND_UP`, `DIV_ROUND_CLOSEST`, `clamp`, and `abs`.

## Integration points

- Display mode-setting code uses the computed PLL dividers when programming display hardware.
- DP mode setting can share one PPLL across DP CRTCs.
- Non-DP modes can share a PPLL for cloned connectors or identical clocks/spread-spectrum settings.
- ASIC-family checks influence divider constraints, notably SI reference/post divider limits.

## Risks

- Divider search is sensitive to units: fractional feedback mode scales by 10, and `dot_clock_p` is calculated back from integer and fractional components.
- Incorrect min/max PLL fields can produce invalid post divider ranges or poor clock matching.
- Sharing decisions depend on current CRTC state; stale `pll_id`, encoder, connector, or adjusted-clock fields can lead to incorrect reuse.
- DP and non-DP sharing rules differ; mixing them can cause display instability.

## Test/build signals

- Build requires DRM KMS, AMDGPU display structures, AtomBIOS encoder helpers, and math helpers.
- Runtime signals include `DRM_DEBUG_KMS` PLL divider logs, successful mode sets, and absence of display clock mismatches.
- Good validation covers fractional and non-fractional PLLs, fixed ref/post divider flags, LCD VCO limits, DP MST or multi-DP sharing, cloned non-DP outputs, and SI vs newer ASIC families.
