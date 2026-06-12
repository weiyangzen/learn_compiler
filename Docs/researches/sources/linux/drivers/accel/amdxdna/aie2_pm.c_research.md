# Research: sources/linux/drivers/accel/amdxdna/aie2_pm.c

## Purpose
- Implements AIE2 power-policy decisions above the generic runtime-PM layer: initial DPM discovery, clock-gating control, and user-visible power-mode transitions.

## Important APIs/Data Structures
- Public entry points: `aie2_pm_init()`, `aie2_pm_set_dpm()`, `aie2_pm_set_mode()`.
- Internal helper: `aie2_pm_set_clk_gating()`.
- Uses `struct amdxdna_dev_hdl` fields such as `dpm_level`, `max_dpm_level`, `dft_dpm_level`, `clk_gating`, `pw_mode`, and `hwctx_num`.

## Control Flow
- `aie2_pm_init()` has two paths: fresh boot walks the DPM clock table to find the maximum supported level, applies it, enables clock gating, and records default policy; resume re-applies the cached DPM level and gating state.
- `aie2_pm_set_dpm()` runtime-resumes the device through `amdxdna_pm_resume_get_locked()`, calls the hardware-specific `set_dpm` callback, caches the new level on success, then drops the PM reference.
- `aie2_pm_set_mode()` translates `POWER_MODE_TURBO`, `HIGH`, and `DEFAULT` into a clock-gating bit plus DPM level, rejecting turbo while hardware contexts are active.

## Dependencies
- Depends on `amdxdna_pm.h` for runtime-PM locking helpers and on the per-device SMU/DPM callback stored in `ndev->priv->hw_ops`.
- Uses AIE2 runtime-configuration messaging through `aie2_runtime_cfg()`.

## Integration Points
- Called from `aie2_pci.c` during initial hardware start and later from state-changing IOCTL paths.
- Feeds solver decisions through `dft_dpm_level`, which the resource solver updates when allocations change required throughput.

## Risks
- Mode transitions span both firmware runtime config and SMU programming; partial success can leave software policy and hardware clocks out of sync.
- Turbo-mode rejection depends on accurate `hwctx_num` accounting.

## Test/Build Signals
- Build signals: linkage against PM helpers, runtime-config messaging, and the hardware `set_dpm` callback.
- Runtime signals: visible clock metadata changes, correct power-mode queries, and stable resume paths that restore the previous DPM and gating state.
