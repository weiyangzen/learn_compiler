# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_pll.h

## Purpose

`amdgpu_pll.h` exposes the display PLL helper interface used by AMDGPU mode-setting code. It contains only prototypes for divider computation and PPLL sharing queries.

## Important APIs/data structures

- `amdgpu_pll_compute` computes divider values for a requested clock using `struct amdgpu_pll`.
- `amdgpu_pll_get_use_mask` reports active PPLL ids across CRTCs.
- `amdgpu_pll_get_shared_dp_ppll` returns a reusable DP PPLL id or `ATOM_PPLL_INVALID`.
- `amdgpu_pll_get_shared_nondp_ppll` returns a reusable non-DP PPLL id when compatible.
- The header references `struct amdgpu_device`, `struct amdgpu_pll`, and `struct drm_crtc`.

## Control flow

Display code includes this header, prepares PLL state and CRTC state, calls the sharing helpers to avoid unnecessary PPLL allocation, and calls `amdgpu_pll_compute` when a new hardware PLL programming set is needed.

## Dependencies

- Requires the includer to have AMDGPU and DRM CRTC type declarations available.
- The implementation depends on AtomBIOS display mode helpers and AMDGPU CRTC state, but this header deliberately does not include those details.

## Integration points

- Used by legacy AMDGPU display paths that still program pixel PLLs directly.
- Integrates with CRTC allocation and encoder-mode checks through the implementation in `amdgpu_pll.c`.

## Risks

- The prototype uses output pointers for all divider results; callers must pass valid storage.
- Frequency units must match the `struct amdgpu_pll` contract used by the implementation.
- The sharing helpers require CRTC state to be current before mode programming.

## Test/build signals

- Header compile failures will surface in display code that includes it.
- Runtime validation is through successful KMS mode setting, especially multi-monitor and PLL-sharing scenarios.
