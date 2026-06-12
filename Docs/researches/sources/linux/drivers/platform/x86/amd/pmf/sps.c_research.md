# Research: sources/linux/drivers/platform/x86/amd/pmf/sps.c

## Purpose

`sps.c` implements Static Power Slider support for the AMD Platform Management Framework. It bridges Linux platform profiles to firmware-defined power and thermal limits, optionally using PMF interface version 2 tables that map platform profile states to APTS granular state indexes. The file also registers the `platform_profile` provider named `amd-pmf` and initializes the default balanced profile at driver startup.

## Important APIs/Data Structures

- `amd_pmf_init_sps()` is the entry point for SPS setup. It loads firmware defaults, applies the initial balanced power limits, and registers `platform_profile_ops`.
- `amd_pmf_set_sps_power_limits()` converts `pmf->current_profile` to the PMF slider mode and applies the matching firmware limits.
- `amd_pmf_update_slider()` sends SET or GET commands for legacy granular slider properties.
- `amd_pmf_update_sps_power_limits_v2()` and `amd_pmf_update_slider_v2()` apply APTS-indexed v2 power limits.
- Static caches include `config_store`, `config_store_v2`, and `apts_config_store`; these hold AC/DC profile values and APTS state data loaded from firmware.
- `amd_pmf_profile_ops` exposes `.probe`, `.hidden_choices`, `.profile_get`, and `.profile_set` to the platform profile subsystem.

## Control Flow

Initialization sets `current_profile` to `PLATFORM_PROFILE_BALANCED`. If firmware advertises `APMF_FUNC_STATIC_SLIDER_GRANULAR`, the driver loads either legacy granular defaults or v2 index plus APTS defaults, depending on `dev->pmf_if_version`. It then calls `amd_pmf_set_sps_power_limits()` to push balanced-mode limits to firmware.

At runtime, `amd_pmf_profile_set()` updates `pmf->current_profile`, optionally notifies firmware through `apmf_os_power_slider_update()`, then applies static slider limits through `amd_pmf_set_sps_power_limits()`. Legacy mode directly indexes `config_store.prop[src][mode]`, while v2 maps Linux-visible modes to `POWER_MODE_BEST_PERFORMANCE`, `POWER_MODE_BALANCED`, or `POWER_MODE_BEST_POWER_EFFICIENCY`, obtains the APTS index from `config_store_v2`, and applies values from `apts_config_store`.

## Dependencies

This file depends on definitions and helpers from `pmf.h`, including PMF command IDs, APMF query helpers, power source constants, platform profile state fields, and fixed-point conversion through `fixp_q88_fromint()`. It integrates with the kernel platform profile framework through `devm_platform_profile_register()` and uses PMF firmware commands through `amd_pmf_send_cmd()`.

## Integration Points

The main integration point is the platform profile subsystem: user profile changes flow into `amd_pmf_profile_set()`. Firmware integration happens through APMF methods such as `apmf_get_static_slider_granular()`, `apmf_get_static_slider_granular_v2()`, `apts_get_static_slider_granular_v2()`, and `apmf_os_power_slider_update()`. The file also exports helpers used by other PMF code, including `amd_pmf_get_pprof_modes()`, `is_pprof_balanced()`, `amd_pmf_update_slider()`, and `amd_pmf_power_slider_update_event()`.

## Risks

The static configuration stores are file-global, so the code assumes one active PMF device or otherwise shared firmware state. Most firmware command calls ignore individual return values, which means partial update failures may leave mixed limits. Index validation for v2 APTS state selection is implicit; malformed firmware tables could drive out-of-range accesses. The legacy GET path casts STT temperature fields to `u32 *`, so structure layout expectations must stay aligned with command output width.

## Test/Build Signals

Build coverage requires `drivers/platform/x86/amd/pmf` with platform profile support and PMF firmware definitions from `pmf.h`. Runtime signals include successful registration of the `amd-pmf` platform profile provider, visible low-power/balanced/performance choices, correct hidden quiet/balanced-performance choices, and PMF command traces when changing profiles on AC and DC. Debug builds with `CONFIG_AMD_PMF_DEBUG` provide dumps for legacy SPS defaults, v2 state indexes, and APTS values.
