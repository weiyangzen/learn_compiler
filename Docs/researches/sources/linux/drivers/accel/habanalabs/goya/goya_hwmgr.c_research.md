# Research: sources/linux/drivers/accel/habanalabs/goya/goya_hwmgr.c

## Purpose
`goya_hwmgr.c` implements the Goya-specific hardware-management sysfs interface for clock and power-management controls. It exposes current and target PLL values, supports switching between automatic and manual PM profiles, stores user-selected manual frequencies in ASIC-private state, and publishes a VRM firmware version attribute.

## Important APIs/data structures
- `goya_set_pll_profile()`:
  - Core helper that writes MME, TPC, and IC PLL targets through firmware using `hl_fw_set_frequency()`.
  - Supports three modes: `PLL_HIGH`, `PLL_LOW`, and `PLL_LAST` (restore cached manual values from `struct goya_device`).
- Sysfs show/store handlers:
  - `mme_clk_show()/store()`
  - `tpc_clk_show()/store()`
  - `ic_clk_show()/store()`
  - `mme_clk_curr_show()`, `tpc_clk_curr_show()`, `ic_clk_curr_show()`
  - `pm_mng_profile_show()/store()`
  - `high_pll_show()/store()`
  - `infineon_ver_show()`
- Attribute groups:
  - `goya_clk_dev_attrs`
  - `goya_vrm_dev_attrs`
  - exported through `goya_add_device_attr()`.
- `struct goya_device` fields used here:
  - `pm_mng_profile`
  - `curr_pll_profile`
  - `mme_clk`, `tpc_clk`, `ic_clk`
  - `goya_work` for delayed automatic frequency work synchronization.

## Control flow
- Read paths:
  - All frequency show handlers first require `hl_device_operational(hdev, NULL)`.
  - Target-frequency readers call `hl_fw_get_frequency(..., false)`.
  - Current-frequency readers call `hl_fw_get_frequency(..., true)`.
  - `pm_mng_profile_show()` converts the enum state to `auto`, `manual`, or `unknown`.
  - `infineon_ver_show()` reads the VRM/Infineon version from `hdev->asic_prop.cpucp_info`.
- Write paths for manual clock targets:
  - `*_clk_store()` handlers reject writes if the device is not operational or if PM mode is `PM_AUTO`.
  - On success they parse the user value with `kstrtoul()`, send the frequency to firmware, and cache it in `struct goya_device`.
- PM-profile switching:
  - `pm_mng_profile_store()` first checks device operational state, then takes `hdev->fpriv_list_lock`.
  - It blocks mode changes while a compute context is active.
  - Switching `manual -> auto` forces a transition path that marks the current profile high, flips the mode to auto, and calls `goya_set_frequency(hdev, PLL_LOW)` so the automatic governor starts from low PLL.
  - Switching `auto -> manual` updates the mode before unlocking, then flushes the delayed work item so the user regains exclusive control over PLL changes.
- `high_pll_store()` is simpler: it updates `hdev->high_pll` after operational and parse checks, changing the value later used when the driver requests the `PLL_HIGH` profile.
- `goya_add_device_attr()` attaches the two attribute arrays to the generic device and VRM attribute groups supplied by the caller.

## Dependencies
- Includes only `goyaP.h`, but through it depends on the shared HabanaLabs device model, PM enums, and firmware frequency helpers.
- Uses firmware-mediated frequency APIs:
  - `hl_fw_set_frequency()`
  - `hl_fw_get_frequency()`
- Uses generic kernel/device infrastructure:
  - sysfs `DEVICE_ATTR_*` macros
  - `dev_get_drvdata()`
  - mutex protection through `hdev->fpriv_list_lock`
  - delayed-work synchronization through `flush_delayed_work()`.

## Integration points
- This file is registered into the main ASIC ops table indirectly through `goya_add_device_attr()`, which `goya.c` publishes as `.add_device_attr`.
- Automatic PM behavior depends on the delayed work initialized in `goya_sw_init()` and scheduled in `goya_late_init()` inside `goya.c`.
- Manual frequency writes update `struct goya_device` caches that `goya_set_pll_profile(PLL_LAST)` can later restore.
- `pm_mng_profile_store()` coordinates with higher-level device usage state via `hdev->is_compute_ctx_active`, so sysfs writes are aware of active compute contexts.

## Risks
- Manual frequency changes are only blocked in `PM_AUTO`; there is no range validation in this file, so correctness depends on firmware rejecting unsafe values.
- The PM-profile transition logic depends on careful locking and delayed-work flushing. Races here could let the background worker override a user-requested manual setting.
- `strncmp("auto", buf, strlen("auto"))` and the equivalent `manual` check accept prefixes like `autoXYZ`, which is permissive and may not be intended.
- The sysfs layer assumes firmware access is healthy. If firmware calls fail after parsing succeeds, cached values may diverge from effective hardware state because the setters do not inspect a return code from `hl_fw_set_frequency()`.

## Test/build signals
- The file has no standalone tests, but it exposes clear runtime signals:
  - `-ENODEV` when the device is not operational.
  - `-EPERM` for writes disallowed by PM mode or active compute contexts.
  - `-EINVAL` on bad numeric input or bad profile strings.
- Build-time signals are straightforward kernel-sysfs ones: attribute definitions must match the expected handler signatures and the shared `struct hl_device` layout.
- Effective validation would require exercising sysfs attributes on hardware while observing firmware-reported frequencies and ensuring the delayed auto-PM worker stops/resumes correctly across profile transitions.
