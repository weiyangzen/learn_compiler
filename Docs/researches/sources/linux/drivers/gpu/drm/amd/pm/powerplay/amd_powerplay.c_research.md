# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/amd_powerplay.c

## Purpose

`amd_powerplay.c` is the top-level legacy PowerPlay integration layer. It creates and destroys `struct pp_hwmgr`, registers the PowerPlay IP block, wires AMDGPU power-management callbacks to hardware-manager operations, handles lifecycle events, and exposes DPM, fan, clock, power limit, display, BACO, sensor, reset, and metrics operations.

## Important APIs/data structures

- `pp_smu_ip_block` exports an `AMDGPU_IP_BLOCK_TYPE_SMC` IP block backed by `pp_ip_funcs`.
- `pp_ip_funcs` supplies AMDGPU IP lifecycle callbacks: early/late init, software/hardware init/fini, suspend/resume, and clock/power gating stubs.
- `pp_dpm_funcs` is the large `struct amd_pm_funcs` callback table consumed by `adev->powerplay.pp_funcs`.
- `amd_powerplay_create()` allocates `struct pp_hwmgr`, initializes device pointers, feature masks, display config, SR-IOV state, and callback registration.
- `pp_swctf_delayed_work_handler()` provides software critical-temperature fail-safe behavior using backend sensor reads and `orderly_poweroff(true)`.
- Many `pp_dpm_*` and `pp_*` wrappers validate `hwmgr`/`pm_en` and delegate to `hwmgr->hwmgr_func` or `phm_*` APIs.

## Control flow

Initialization starts with `pp_early_init()`, which creates `pp_hwmgr` and calls `hwmgr_early_init()` to select backend function tables. `pp_sw_init()` initializes the SMU manager and delayed SW CTF work, while `pp_hw_init()` starts hardware DPM through `hwmgr_hw_init()`. `pp_late_init()` completes initial power-state adjustment and optionally reserves an SMU private buffer. Shutdown reverses this through delayed-work cancellation, `hwmgr_hw_fini()`, firmware release, private-buffer free, and `amd_powerplay_destroy()`.

Runtime callback flow is mostly validation plus dispatch. Power-state requests go through `hwmgr_handle_task()`, clock and display requests go through `phm_*` wrappers, and direct backend features call entries in `hwmgr->hwmgr_func`. `pp_dpm_en_umd_pstate()` tracks UMD profile entry/exit by saving and restoring forced DPM levels. `pp_dpm_switch_power_profile()` maintains a workload mask and applies the highest-priority active workload when not in manual DPM mode.

## Dependencies

The file depends on AMDGPU core device state, CGS device creation, firmware release, BO allocation/mapping, SR-IOV helpers, DPM internal interfaces, `hwmgr` and `power_state` APIs, Linux delayed work, and orderly reboot/poweroff support. Most feature operations depend on backend-populated `hwmgr_func` callbacks.

## Integration points

It is the bridge between the AMDGPU IP scheduler, the public AMD power-management function table, display-core consumers, sysfs/OverDrive-style controls, SMU firmware loading, and chip-specific hardware managers. It also owns `adev->powerplay.pp_handle`, `adev->powerplay.pp_funcs`, `adev->pm.dpm_enabled`, SMU private buffer allocation, and SW CTF delayed work lifetime.

## Risks

Most wrappers assume `hwmgr->hwmgr_func` is valid after early initialization; missing backend callbacks usually return `-EINVAL`, `-EOPNOTSUPP`, or log ratelimited messages. `pp_dpm_set_pp_table()` copies `size` bytes into a buffer allocated with `soft_pp_table_size`, so caller-side size discipline is important. SW CTF can power off the system if sensor reads fail to prove temperatures are below threshold. Some callback return types encode errors in enum-like values, and several operations intentionally return success when unsupported, which can hide backend omissions.

## Test/build signals

Build signals include successful linking of `pp_smu_ip_block` and all backend callbacks referenced by hwmgr initialization. Runtime signals include successful AMDGPU IP init/fini, firmware loading, DPM enablement, sysfs clock/fan/power-profile operations, display clock queries, suspend/resume, BACO state transitions, and SW CTF delayed-work cancellation during shutdown.
