# Research: sources/linux/drivers/gpu/drm/radeon/vce_v2_0.c

## Purpose
`vce_v2_0.c` implements VCE 2.0 BO sizing, resume memory-controller setup, and clock-gating control for CIK-era Radeon hardware. It updates the VCE cache addressing model and dynamic clock-gating registers relative to v1.0.

## Important APIs/Data Structures
- Public functions include `vce_v2_0_enable_mgcg()`, `vce_v2_0_bo_size()`, and `vce_v2_0_resume()`.
- Internal helpers include `vce_v2_0_set_sw_cg()`, `vce_v2_0_set_dyn_cg()`, `vce_v2_0_disable_cg()`, and `vce_v2_0_init_cg()`.
- VCE memory layout constants define 256 KiB firmware, 64 KiB stack, and per-handle data sizing.

## Control Flow
- `vce_v2_0_enable_mgcg()` checks `RADEON_CG_SUPPORT_VCE_MGCG` and chooses dynamic clock gating by default; the local `sw_cg` debug variable can switch to software gating.
- Resume disables selected gates, programs LMI/cache/swap/VM registers, writes the 40-bit cache BAR, partitions the VCE BO into firmware/stack/data windows, enables trap interrupts, and initializes clock-gating delays.
- BO sizing validates firmware size against the fixed firmware window and returns total firmware/stack/data size.

## Dependencies
- Includes `linux/firmware.h`, `radeon.h`, `radeon_asic.h`, `cikd.h`, and `vce.h`.
- Uses VCE register bitfields from CIK definitions and Radeon clock-gating flags.

## Integration Points
- Used by CIK Radeon VCE ASIC callbacks.
- Exposes `vce_v2_0_enable_mgcg()` to DPM code through `vce.h`.
- Shares common Radeon VCE firmware loading and ring management outside this file.

## Risks
- Clock-gating register programming is timing/hardware sensitive; wrong gated/ungated states can break firmware execution.
- Address programming differs from v1.0 by using `VCE_LMI_VCPU_CACHE_40BIT_BAR`; callers must dispatch to the correct generation.
- `sw_cg` is intentionally local/debug-only, so behavioral changes require source edits rather than runtime configuration.

## Test/Build Signals
- Build validates CIK VCE register definitions and exported generation hooks.
- Runtime validation includes VCE firmware resume, trap interrupt operation, encode workloads, and DPM toggling of VCE MGCG.
