# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dpll_mgr.h

## Purpose
`intel_dpll_mgr.h` defines the display PLL management contract for i915 display code. It describes shared and private DPLL identifiers, per-platform hardware state layouts, the atomic state container for DPLLs, and the exported operations used by CRTC/encoder modeset code to compute, reserve, enable, disable, verify, and dump PLL state.

## Important APIs/data structures
The central public types are `enum intel_dpll_id`, `struct intel_dpll_hw_state`, `struct intel_dpll_state`, `struct dpll_info`, and `struct intel_dpll`. `intel_dpll_hw_state` is a union over platform-specific layouts such as `i9xx`, `hsw`, `skl`, `bxt`, `icl`, `mpllb`, `cx0pll`, and `ltpll`, allowing the manager implementation to compare and program state generically while preserving platform detail. `struct intel_dpll` tracks the current `state`, atomic index, active pipe mask, on/off state, static `info`, and a runtime PM `wakeref`. Public APIs include `intel_dpll_compute()`, `intel_dpll_reserve()`, `intel_dpll_release()`, `intel_dpll_enable()`, `intel_dpll_disable()`, `intel_dpll_swap_state()`, `intel_dpll_readout_hw_state()`, and verification helpers.

## Control flow
Modeset code computes a candidate PLL state for a CRTC/encoder, reserves a matching shared DPLL, updates active masks during commit, enables/disables hardware around the pipe enable sequence, and finally swaps or releases atomic state. Readout/sanitize paths reconstruct boot or firmware-programmed PLL state before normal atomic commits take over.

## Dependencies
This header depends on Linux integer types and `intel_display_power.h`. It forward-declares display, atomic, CRTC, encoder, printer, TC port, and reference tracking types to avoid pulling full display headers into every user.

## Integration points
DPLL IDs map directly to platform register programming in implementation files outside this work item. CRTC state stores chosen DPLL state, encoders request PLLs through compute/reserve hooks, power management uses `power_domain` and `wakeref`, and debug/state-checking code uses dump/compare/verify APIs.

## Risks
The ID enum intentionally aliases numeric values across platforms; consumers must interpret IDs in platform context. The union hardware state demands exact matching between platform and active member. Incorrect pipe masks, active masks, or compare logic can cause shared PLL reuse with incompatible register values.

## Test/build signals
Build coverage should catch prototype or type mismatches. Runtime confidence comes from modeset success, state checker output from `intel_dpll_state_verify()`, debug dumps, and lack of PLL enable/disable assertions during hotplug, suspend/resume, and atomic modeset tests.
